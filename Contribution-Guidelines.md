# Contributing to _PickerKit_

The following is a set of guidelines for contributing to _PickerKit_ on GitHub.

> Above all, thank you for your interest in the project and for taking the time to contribute! 👍

## I want to report a problem or ask a question

Before submitting a new GitHub issue, please make sure to

- Read the usage guide on [the README](https://github.com/Pondorasti/PickerKit/#usage).
- Search for [existing GitHub issues](https://github.com/Pondorasti/PickerKit/issues).

If the above doesn't help, please [submit an issue](https://github.com/Pondorasti/PickerKit/issues) with the following [format](https://github.com/Pondorasti/PickerKit/tree/master/.github/ISSUE_TEMPLATE) on GitHub.

## I want to contribute to _PickerKit_

### Prerequisites

To develop _PickerKit_, you will need to use an Xcode version compatible with the Swift version specified in the [README](https://github.com/Pondorasti/PickerKit/#requirements).

### Checking out the repository

- Click the “Fork” button in the upper right corner of repo
- Clone your fork:
    - `git clone https://github.com/<YOUR_GITHUB_USERNAME>/PickerKit.git`
- Create a new branch to work on:
    - `git checkout -b <YOUR_BRANCH_NAME>`
    - A good name for a branch describes the thing you’ll be working on, e.g. `voice-over`, `fix-font-size`, etc.

That’s it! Now you’re ready to work on _PickerKit_. Open the `PickerKit.xcodeproj` workspace to start coding.

### Things to keep in mind

- Please do not change the minimum iOS version
- Always document new public methods and properties

### Testing your local changes

Before opening a pull request, please make sure your changes don't break things.

- The framework and example project should build without warnings
- The example project should run without issues.

### Submitting the PR

When the coding is done and you’ve finished testing your changes, you are ready to submit the PR to the [main repo](https://github.com/Pondorasti/PickerKit). Some best practices are:

- Use a descriptive title
- Link the issues that are related to your PR in the body

## I want to add my app to the README

If you want to add your app to the README, please do so in the ["Apps Using _PickerKit_"](https://github.com/Pondorasti/PickerKit#apps-using-bulletinboard) section.

Add your entry in alphabetical order. You need to respect this format when writing your entry:

```
- [App Name as it appears on the App Store](app store link)
```

Make sure you are using the "geo.itunes.apple.com" domain in your link. We won't accept submissions with a description or multiple links.

## Code of Conduct

Help us keep _PickerKit_ open and inclusive. Please read and follow our [Code of Conduct](https://github.com/Pondorasti/PickerKit/wiki/Code-of-Conduct).

## License

This project is licensed under the terms of the MIT license. See the [LICENSE](https://github.com/Pondorasti/PickerKit/blob/master/LICENSE) file.

_These contribution guidelines were adapted from [_BulletinBoard_](https://github.com/alexaubry/BulletinBoard) guides._