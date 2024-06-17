# Create a new release

In order to publish a new version of the gem, you need to do the following:
- Open a new branch from `main` following the standard `releases/v0.3.0`, for example
- In this branch, the version of the gem on the file `lib/chargify_wrapper/version.rb` and its spec
- Create a new PR pointing to `main`, documenting the version bump. No need for description in this PR

After the PR gets merged, create a new [release](https://github.com/blinkbid/chargify_wrapper/releases), with a tag matching the version you changed and generating releases notes.

With, any project that might use this gem can update to the new version. 