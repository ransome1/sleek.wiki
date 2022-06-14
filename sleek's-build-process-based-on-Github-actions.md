This page is relevant only for collaborators with sufficient permissions to this repository.

The process of building and releasing sleek to Github is fully automated, using Github actions (if you care for the details here is the workflow script: https://github.com/ransome1/sleek/blob/master/.github/workflows/github-ci.yml).

Let me walk you through how to build a test release.

1. In the package.json you need to bump up the version in general. For a test release, I introduced the convention of declaring these releases to "release candidates". If you want to start building test releases for a future v1.2.2 you should name the first test release 1.2.2-rc.1. The second one is 1.2.2-rc.2
2. You need to push a commit to either the master or the develop branch. This commit needs to contain the version number, of course
3. You need to create a tag. That is important, because the build process is triggered by tag creation. Let’s assume you create the first test build for version 1.2.2:
- `git tag v1.2.2-rc.1`
- `git push —tags` (This will trigger the build process and use the last push to either master or develop for its source code)
4. Now you can take a look at the build process and if it runs through or comes up with a build error: https://github.com/ransome1/sleek/actions
- Optional and hopefully not necessary: Usually this process will create a version draft for you and add the builds to it. Sometimes this doesn’t work. In that case, you can manually cancel the build process and navigate to the „Tag“ section on Github and create a draft based on the tag you wish: https://github.com/ransome1/sleek/tags. Don't publish the draft yet, because if you do, the builds can't be added to the release anymore.
- Optional: Restart the build process manually here: https://github.com/ransome1/sleek/actions. The builds should now be added to your draft.
5. Check if the draft is associated with the right tag (v1.2.2-rc.1), add the title (1.2.2-rc1) and enter a description of the changes you made. Check the `Pre-release` checkbox. Like this, the release will be excluded from the auto update process and won't be featured on Github as the latest release. Publish the release.