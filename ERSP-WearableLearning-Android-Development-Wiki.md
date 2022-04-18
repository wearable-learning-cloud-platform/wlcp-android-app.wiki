Welcome to the **ERSP - WearableLearning Android Development Wiki**. This wiki is the key resource for ERSP students developing on the **WearableLearning Android App Platform** (shorthand: _WLApp_) and provides information on the key git branches used for ERSP WearableLearning Android app development, the development flow and processes followed for app development, and how to manage changes and pull requests.


## WearableLearning Android App Repository

The main repository (shorthand: "_repo_") for WearableLearning Android app development is the `wlcp-android-app` repo. This repo houses all the branches used for development by the WearableLearning Android app development team. In particular, it houses the _specific branches_ that ERSP students will use for development, which is explained in the next section.


## ERSP WearableLearning Android App Branches

All **ERSP WearableLearning Android** development will be done on **ERSP**-specific branches. These branches are prefixed by `dev-ersp`, followed by the date the development branches were generated. 

As of 17 April 2022, there are four (4) key branches used for WearableLearning Android app development by ERSP students:
1. [`dev-ersp-04172022-1`](https://github.com/wearable-learning-cloud-platform/wlcp-android-app/tree/dev-ersp-04172022-1)
2. [`dev-ersp-04172022-2`](https://github.com/wearable-learning-cloud-platform/wlcp-android-app/tree/dev-ersp-04172022-2)
3. [`dev-ersp-04172022-3`](https://github.com/wearable-learning-cloud-platform/wlcp-android-app/tree/dev-ersp-04172022-3)
4. [`dev-ersp-04172022-4`](https://github.com/wearable-learning-cloud-platform/wlcp-android-app/tree/dev-ersp-04172022-4)

Each ERSP student will be assigned to develop code on one of these ERSP development branches. Please get in touch with [Dr. Francisco Castro](https://github.com/franciscastro) (fcastronorwo at umass dot edu) to get your ERSP branch assignment.


## ERSP WearableLearning Android App Development Process

The Android app features development process for ERSP students follows this workflow:

1. Fork the [`wlcp-android-app`](https://github.com/wearable-learning-cloud-platform/wlcp-android-app) repository to create a copy of `wlcp-android-app` in your GitHub account. 

2. [Clone](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) your assigned branch into your machine for local development. 

> Example: Francisco is an ERSP student who will be working on feature proposals for the WearableLearning Android platform. He has been assigned to the `dev-ersp-04172022-2` branch. As such, he cloned the `dev-ersp-04172022-2` branch locally into his machine for development.

3. Once you've cloned your assigned ERSP development branch (e.g., `dev-ersp-04172022-2`), you can now write and commit WLApp code in your local development branch on your machine. Typically, you would be developing your code in [Android Studio](https://developer.android.com/studio) wherein you can use the Git features of Android Studio to work and sync with your assigned WLApp repository development branch.

4. When the feature code you've developed is ready for review and testing, you are **required** to submit a [pull request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) to the WearableLearning Team's main `wlcp-android-app` repository (not your forked version). Your pull request to the main `wlcp-android-app` should be to the same development branch assigned to you. A member of the WearableLearning Android Platform team will review and test your code.

> Example: Francisco is an ERSP student who has completed his work on the fork of `wlcp-android-app`, within his assigned development branch, `dev-ersp-04172022-2`. He submits a pull request to the main `wlcp-android-app` repository of the WearableLearning Android Development team and makes sure that the pull request is directed to the branch of the same name as his assigned development branch, `dev-ersp-04172022-2`.


## Commit Message Guidelines for WearableLearning Android App Development

One key component of your development work are the *code commits* that you will be committing to your development branch. Your commits *should always* have a *commit message*. Your code commit messages should be descriptive of the changes you made so that the commits can be referenced later during testing and code review. 

Some guidelines for effective code commit messages are as follows:
* Succinctly describes the changes/updates/additions for the code commit
* References the appropriate GitHub issue number (if any)
* Succinctly describes any existing issues for the code commit

> Example: Francisco needed to add a new `TextView` element in the app interface that displays information to the user. After he finishes adding the code to successfully implement this, he commits his changes to his development branch (`dev-ersp-04172022-2`) with the commit message: `Added the username TextView element to display the username on screen`.


## Testing Games for WearableLearning Android App Development

### Setting up the Android emulator for testing

For testing the WLApp in the Android Studio emulator, the following settings are typically used:
1. Model: Pixel 5
2. API Level: 30 (Release name: R)

### Testing with provided test games

The ERSP development branches have two (2) mock games that can be used for testing. These games can be found in the `res > raw` project directory of your assigned ERSP development branch:
1. `game11.json` (Game PIN 11)
2. `game12.json` (Game PIN 12)

When testing the WLApp on the emulator, the above games can be tested by entering the respective game PINs (e.g., 11) on the `MainActivity` screen.

### Testing with custom games

For creating and testing your own custom games, you will have to create a new `.json` file with the naming format `game<PIN number>.json` (e.g., `game77.json`). Make sure to also place your JSON file in the `res > raw` project directory. Follow the format from the provided test games and populate the fields of your own custom games accordingly.

You will also need to edit line 2 of `res > raw > data.json` to include the game PIN value of your custom game.


## Testing Accounts for WearableLearning Android App Development

### Testing with provided test accounts

The ERSP development branches have three (3) mock accounts that can be used for testing. Note that WearableLearning has been built to not require accounts for playing games, so you *do not* need to log in with account credentials to playtest games. These mock accounts are located in the `data.json` file within the `res > raw` project directory of your assigned ERSP development branch. The playtest account details can be found within the `accounts` field of `data.json`.