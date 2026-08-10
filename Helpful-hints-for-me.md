
The security settings were quite a challenge for me.

The account specific security settings are found under the account icon in the upper right corner:
In the SSH and GPG keys page I can import a public SSH key, that I have to generate in my local git environment.generate a ssh-key. The new key requires a passphrase that is asked for every time, you try to connect with github.

[This page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) describes how to generate a ssh-key on your local machine

[This page](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) describes how to import your SSH public key to github.

After that, you have to type "ssh -T git@github.com" in your terminal and confirm github's fingerprint with yes.

So far the basics just to interact with githup for coding.

The next time I had to do with settings were when I tried to build an image on ghcr.io.
This page has a good description of how to publish an image:
https://dsri.maastrichtuniversity.nl/docs/guide-publish-image/#publish-to-github-container-registry

The settings, that are meant with the sentence "Create a Personal Access Token for GitHub packages at https://github.com/settings/tokens/new" are in the project menu on the very right. These tokens are just to authorize people or workflows to do a certain task.
They are called secrets. The needed next page is called "secrets and variables" and then "Actions" in the left side menu.
On that page you select the area for "Repository secrets".
Then the following rights have to be granted to that token:
    write:packages: publish container images to GitHub Container Registry
    delete:packages: delete specified versions of private or public container images from GitHub Container Registry




