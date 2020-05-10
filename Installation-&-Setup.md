## Installing the project

Pull/fork the github repo and run `npm i -s`; this will save all dependencies **locally**

## Setting up your blog content

Create a github repo with a `posts` and `images` directory in the root of the project. Place your `.md` files in the `posts` directory, and any images you want to use in your `images` directory.

NOTE: When you reference images in your markdown, you should use the path `/images/posts/image-file.jpg` instead of `/images/image-file.jpg` or `/../images/image-file.jpg`, etc. This is because the application will place the images in a `posts` directory inside the `static/images` directory in Nuxt. This will ensure you can still use an `images` directory in the app and not have nested images in your posts.

Alternatively, you can tweak this after forking the repo by updating the `plugins/manifest.js` file.

## Manifesting blog content

To manifest blog content from your own github repo, simply run `npm run generate`, `npm run manifest`, `npm run dev`, or `npm run start` with the following environment variables prepending the command:

`USER`: The Username of your github account to access your posts repo

`PASS`: The password for accessing -- this should ultimately be a restricted github access token you create in your account, not your actual password.

`REPO`: The URL of the github repo without HTTP(s), for example: `github.com/user/my-posts`
