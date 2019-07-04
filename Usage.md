This is a fabric mod template! Feel free to import, but you'd better read the instructions.

# Customize
You first need to change [gradle.properties](https://github.com/liachmodded/carttemplate/blob/master/gradle.properties) so that they refer to the right classes, etc. 

To change the license used, change the [LICENSE](https://github.com/liachmodded/carttemplate/blob/master/LICENSE) and [HEADER.txt](https://github.com/liachmodded/carttemplate/blob/master/HEADER.txt) to the license and the header you want.

In order to make Travis CI build correctly, you need to change [these lines](https://github.com/liachmodded/carttemplate/blob/eba91b9d89177028b14075d1fc2c302a12195687/.travis.yml#L48-L53) to refer to the correct repositories. 

You can consider adding more dependencies, such as [uncommenting the fabric api dependency](https://github.com/liachmodded/carttemplate/blob/eba91b9d89177028b14075d1fc2c302a12195687/build.gradle#L29).

Don't forget to update your [readme](https://github.com/liachmodded/carttemplate/blob/master/README.md) as well!

# Structure
There are three source sets in this project: main, code, and data.

Put your mod code in code source set, data generator in data source set, and your resources in main source set.

Make sure you change the data generator reference in gradle.properties when you move your data generator class!

# Environmental variables in Travis CI
You need to add these environmental variables to the Travis CI settings of your repository.
![Settings page](https://user-images.githubusercontent.com/7806504/60658030-f2ecfd00-9e84-11e9-8a3f-41bd87297351.png)
## `GITHUB_OAUTH_TOKEN`
The GitHub OAuth token, required for publishing to GitHub releases and deploying Javadocs to GitHub pages. You need to use an OAuth token (or [create a new one](https://github.com/settings/tokens/new)) with these permissions:

![public_repo and repo:deployment](https://user-images.githubusercontent.com/7806504/60656774-a7d1ea80-9e82-11e9-91f2-057022f78b93.png)

Make sure the token's owner has write access to your repository (in case you are using a bot account)

## `bintray_user`
The username used for Bintray uploading.

## `bintray_key`
The API key for the user account that does the bintray upload.
You can go to [Bintray user settings](https://bintray.com/profile/edit) and go to the "API Key" section in the bottom to retrieve it.