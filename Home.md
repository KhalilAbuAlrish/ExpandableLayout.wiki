# settings.gradle # 

dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()

      ##   maven { url 'https://jitpack.io' } ## 
    }
}


# build.gradle # 
implementation 'com.github.iammert:ExpandableLayout:1.4.1'