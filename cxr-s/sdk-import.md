SDK Import
This chapter takes the use of Kotlin DSL (build.gradle.kts) as an example

Configure Maven Repository
The CXR-S SDK utilizes Maven for online management of SDK packages.

Maven repository address: (“https://maven.rokid.com/repository/maven-public/”)

Locate the settings.gradle.kts file and add the Maven repository to the repositories section within the dependencyResolutionManagement node.



pluginManagement {
    repositories {
        google {
            content {
                includeGroupByRegex("com\\.android.*")
                includeGroupByRegex("com\\.google.*")
                includeGroupByRegex("androidx.*")
            }
        }
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        maven {
            url = uri("https://maven.rokid.com/repository/maven-public/")
        }
        mavenCentral()
    }
}
 
rootProject.name = "CXRServiceDemo"
include(":app")
Dependency Import
CXR-S SDK Package (“com.rokid.cxr:cxr-service-bridge:1.0-20260522.063600-105”).

> **Version note (upstream check 2026-12-04, not part of the upstream text).** The snapshot build pinned in upstream documentation has varied over time: the glasses-side "SDK 导入" chapter in the CXR-L v1.1.2 documentation shows `1.0-20250519.061355-45`, while the published Maven POMs for `client-l` 1.1.1 and 1.1.2 depend on `1.0-20260715.121510-107`. Maven metadata for `com.rokid.cxr:cxr-service-bridge` also lists release versions from `1.0` up to `1.10.4` (`<release>1.10.4</release>`, lastUpdated `20261201070030`), for which no changelog was found on the portal pages read that day; those releases have not been examined for this repository. The build shown on this page was pinned before this check and is left unchanged.

Add the dependency in the dependencies node of the build.gradle.kts file.

Note: The SDK requires setting minSdk ≥ 28.

//...Other Settings
android {
    //...Other Settings
    defaultConfig {
        //...Other Settings
        minSdk = 28
    }
   //...Other Settings
    
}
dependencies {
   //...Other Settings
    implementation("com.rokid.cxr:cxr-service-bridge:1.0-20260522.063600-105")
}
