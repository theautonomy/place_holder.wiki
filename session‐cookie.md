* https://codefarm0.medium.com/understanding-jsessionid-a-deep-dive-into-spring-boot-session-management-f48d3920129e
* https://www.baeldung.com/java-servlet-cookies-session

The fetch pulled mostly the site's navigation menu — the actual article content got cut off before I could see it. Let me get the real content.Now I have the actual content. Here's how SSO works in PingAM (formerly OpenAM/ForgeRock AM):

## The basic idea

SSO lets users who authenticate to AM access multiple independent services from a single login session, by storing the authenticated session as an HTTP cookie. Once you log in once, that session cookie gets sent along with requests to every other protected app in the same domain — so you don't have to log in again for each one.

**Why it "just works" within one domain:** browsers automatically send cookies scoped to a domain along with any request to that domain. So if AM and all your apps live under, say, `.example.com`, one login cookie covers all of them.

**Where it breaks:** cookies are domain-scoped by browser design. When you have multiple distinct domains in a single organization, cookies set in one domain are not returned to servers in another domain. So plain SSO stops working the moment you cross domains (e.g., `.internal.net` → `.example.net`).

## Cross-Domain SSO (CDSSO) — Ping's fix for that

CDSSO is an AM-specific capability that provides SSO inside the same organization, either within a single domain or across domains. it removes the constraint of tying SSO to a single DNS domain, simplifying deployment.

How it's implemented: web agents and Java agents wrap the SSO session token inside an OpenID Connect (OIDC) JSON Web Token (JWT). During the CDSSO flow, the agents create cookies for the different domains specified in the agent profile, and the oauth2/authorize endpoint authorizes the different cookie domains as required.

In plain terms: instead of relying on one cookie the browser reuses everywhere, AM issues a signed JWT that acts as a portable proof of authentication. An agent sitting in front of the target app in the *other* domain receives that token, validates it, and then mints its own local cookie for that domain — effectively "transplanting" the session across the domain boundary.

A concrete flow (from the related PingGateway CDSSO docs, which implement the same mechanism) looks like this:
1. User hits a protected resource in Domain B, no valid session cookie there → redirected to AM (Domain A) to authenticate.
2. User logs in at AM.
3. AM calls back to Domain B's gateway/agent redirect endpoint, passing a **CDSSO token** (with a nonce for replay protection).
4. The agent/gateway checks the nonce found inside the CDSSO token to confirm the callback comes from an authentication initiated by itself, then constructs a local cookie using the domain configured in the agent profile.
5. That local cookie gets set in the browser, and the browser is redirected back to the originally requested resource — now with a valid session in Domain B too.

## When to use what

- **Same domain, same org** → plain SSO cookie is enough.
- **Different domains, same org** → CDSSO (JWT-based token handoff via agents/gateway).
- **Across multiple organizations, or integrating with other access management software** → use AM's federation capabilities instead, like OAuth 2.0 or SAML 2.0. CDSSO is an internal, AM-specific mechanism; federation protocols are the standards-based option for talking to external identity providers/relying parties.

One nuance worth knowing: for organizations already relying on AM's session and policy services, CDSSO is often positioned as an alternative to doing SSO through OpenID Connect — i.e., if you're all-in on the Ping stack, CDSSO can be simpler than standing up a full OIDC relationship, but if you need interop with third parties, OIDC/SAML is the way to go.

Want me to go deeper on any one piece — e.g., the actual sequence diagram/flow for CDSSO, how session storage (client-side vs CTS/server-side) affects this, or how it compares to just doing OAuth2/OIDC everywhere?

That's the six-stage handoff. A bit more on what's happening at each step:

**1-2. Browser hits the app, agent bounces it to AM.** The web/Java agent (or PingGateway) sitting in front of the app in domain B sees there's no valid local session cookie, so it redirects the browser to AM, which lives in domain A.

**3. AM authenticates and issues a token.** After the user logs in, AM doesn't just set a cookie (that cookie is scoped to domain A and useless in domain B). Instead it creates a **CDSSO token** — the SSO session wrapped inside an OIDC JWT — and includes a **nonce** to prevent replay.

**4. The browser carries the token across the domain boundary itself.** AM responds with an HTML page containing an autosubmit form, which the browser immediately posts to the agent's redirect endpoint back in domain B. This is the actual trick that gets around the same-origin cookie restriction — the *browser* is the courier, not a server-to-server call.

**5. The agent validates and mints its own cookie.** It verifies the token's signature (via AM's JWK set or a configured secret), checks the nonce found inside the CDSSO token to confirm the callback really did originate from a request it initiated (this stops a forged callback from just handing itself a valid session), then constructs a local cookie scoped to domain B.

**6. Normal service resumes.** The browser is redirected back to the originally requested URL with its new domain-B cookie, and the agent forwards the request to the app as an authenticated session.

A couple of practical gotchas worth knowing:
- The cookie's domain and path in the agent config must exactly match what's set up in the AM agent profile, or the app never receives the cookie.
- If you're doing this behind PingGateway rather than a native agent, `sameSite` on the session cookie has to be `none` (with `secure: true`) — otherwise the browser won't send the cookie carrying the nonce along with the form POST, and validation fails.
- CDSSO is for SSO *within one organization*, possibly across DNS domains. If you need to federate identity with an outside party, that's OAuth 2.0 / SAML territory instead.

Here's a concrete walk-through using the domains Ping's own docs use as an example.

## The setup

Say your organization runs:
- **AM** at `sso.internal.net` (domain: `.internal.net`)
- **An HR app** at `hr.example.net` (domain: `.example.net`)

Same company, same AM instance protecting both — but two different DNS domains.

## Why plain SSO fails here

When AM authenticates the user, it sets a session cookie scoped to `.internal.net`. The browser will happily attach that cookie to any request to `*.internal.net` — but by cookie-scoping rules, it will never send it to `hr.example.net`. As far as the browser's concerned, those are two unrelated sites. So even though it's the same AM, the same user, and the same organization, the HR app never sees a session and the user gets bounced to log in again.

This is exactly the scenario the docs call out: CDSSO allows AM servers in the DNS domain .internal.net to provide authentication and authorization to web and Java agents from the .internal.net domain and other DNS domains, such as .example.net.

## How CDSSO makes it work anyway

1. User goes to `hr.example.net`, no cookie present for that domain.
2. The agent in front of the HR app redirects to `sso.internal.net` to authenticate.
3. AM logs the user in and issues a CDSSO token (the JWT-wrapped session), instead of relying on a cookie to carry the session across.
4. The browser autosubmits that token to a redirect endpoint back at `hr.example.net`.
5. The HR app's agent validates the token and nonce, then mints its **own** cookie scoped to `.example.net`.

Now the user has two separate cookies — one for `.internal.net`, one for `.example.net` — but only had to log in once. That's the "single" in single sign-on despite crossing domains.

## Where the boundary of CDSSO stops

This mechanism is for internal cross-domain SSO within one org. If instead the HR app were run by a third-party SaaS vendor (a different organization entirely, not just a different domain you control), for SSO across multiple organizations or when integrating with other access management software, you'd use AM's federation capabilities, such as OAuth 2.0 or SAML 2.0 instead of CDSSO — CDSSO assumes both sides trust the same AM agent-profile configuration, which isn't something you'd hand to an external vendor.

Want me to sketch the same two-cookie-domains picture as a quick visual, or go into how this differs when it's PingGateway in front of the app instead of a native web/Java agent?