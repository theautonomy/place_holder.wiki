brew install moderneinc/moderne/mod

https://docs.openrewrite.org/recipes

 mvn rewrite:run   -Drewrite.activeRecipes=org.openrewrite.maven.UpgradeDependencyVersion   -Drewrite.options="groupId=com.google.guava,artifactId=*,newVersion=33.5.0-jre"