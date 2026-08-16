The security settings were quite a challenge for me.

The account specific security settings are found under the account icon in the upper right corner:
In the SSH and GPG keys page I can import a public SSH key, that I have to generate in my local git environment. The new key requires a passphrase that is asked for every time, you try to connect with github.

[This page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) describes how to generate a ssh-key on your local machine

[This page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) describes how to import your SSH public key to github.

After that, you have to type "ssh -T git@github.com" in your terminal and confirm github's fingerprint with yes.

So far the basics just to interact with githup for coding.

The next time I had to do with settings were when I tried to build an image on ghcr.io.
This page has a good description of how to publish an image:
https://dsri.maastrichtuniversity.nl/docs/guide-publish-image/#publish-to-github-container-registry
For this task you have to generate a personal access token on (https://github.com/settings/tokens/new) in [Settings](https://github.com/settings/profile) [Developer Settings](https://github.com/settings/apps)
Here you are as well in the account settings, this time in the lowest sub menu.

The settings, you need for the github intern build workflow is in the project menu on the very right. These tokens are just to authorize people or workflows to do a certain task.
They are called secrets. The needed next page is called "secrets and variables" and then "Actions" in the left side menu.
On that page you select the area for "Repository secrets". You have to give a name and the token as secret value. You then can refer to this name in the build-template for the github workflow.

16. Aug 2026:
I have changed the from line in the Dockerfile from alpine:latest to alpine:3.24 to be able to configure the update worklow. My suggestion is, that I receive automated Pull Requests if alpine releases an update to its docker image.



