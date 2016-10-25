#GdxState

GdxState is a helper library for your libGdx projects.  If you are making a game you would use GdxState to handle the game state.  You are free to use the source code any way you wish.  Its features are outline in its java doc.  A demo game is provided to start you off.

##To use in your project (These instructions are for Eclipse/Gradle)

1. Create your libGdx gradle project with gdx-setup.jar
2. Import your gradle project into your eclipse workspace
3. The current version of libGdx uses JDK 1.6.  If you do not have this, you will have to edit the project's build files to target your JDK version.  In the build.gradle file: for the android project change jdt's sourceCompatibility and targetCompatibility, for core project change sourceCompatibility, for desktop project change sourceCompatibility and for html project change sourceCompatibility.
4. Select all the projects.  Right-Click and go to gradle.  Select refresh gradle.  Everything should be ok now.
5. Inside your core project, add a new folder called libs.  Copy the gdxstate.jar file into this folder.
6. Add to the core project's build.gradle file the code: 
dependencies{
	compile fileTree(dir: 'libs', include: ['*.jar'])
}
7. Right-Click the core project, goto Gradle - Refresh Gradle Project. Now you can start coding with GdxState.

##Running & Distributing of Desktop project

Even thought it is possible to run the desktop project with Eclipse, it is recommended to use gradle.

1. Open a terminal in the root folder.  This is the folder that contains the file gradlew.
2. To run your project type: ./gradlew desktop:run
3. To distribute your project you need the jar file gradle creates in desktop/build/libs.  First type: ./gradlew desktop:dist