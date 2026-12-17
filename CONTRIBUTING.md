# Contributing

:construction_worker: Many thanks for considering contributing to **BlueBanquise**. :construction_worker:

Please do not hesitate to contact me using [issues](https://github.com/bluebanquise/bluebanquise/issues) or [discussions](https://github.com/bluebanquise/bluebanquise/discussions), I will be glad to help you! :raising_hand:

Please keep in mind I am developing BlueBanquise as a **best effort** on my free personal time.

You will find here some basic guidelines to contribute.

## Reporting bugs

If you encounter any bug, please open an issue.
An issue template is generated when creating a bug issue. Try to comply with it to fasten my answer.

I may ask you more questions then, or even to provide part of your inventories.
Feel free to refuse, I will **never** take offense.

Do not provide security related data (ssh key, passwords, etc) in your reports.

## Asking for new features / enhancements

If you need new features, please open an issue using the feature request template.

## Pull Requests

All contributions must pass through a Pull Request, to ensure easy reviewing of modifications.

I will then do my best to answer you and test your contribution as soon as possible, before merging it.
I may iterate with you to converge before merging to master branch.

All commits of a Pull Request must be signed off (see [Developer Certificate of Origin](#developer-certificate-of-origin-dco) below).
Pull Requests with unsigned commits cannot be merged.

## License of contributions

The stack is under the [MIT License](LICENSE). This choice is based on a wish to allow everyone to use it.

By submitting a contribution to BlueBanquise (code, documentation, or any other content proposed through a Pull Request, a patch, an issue or a discussion), you agree that:

* your contribution is licensed under the MIT License, the same license as the project ("inbound = outbound");
* you keep the copyright of your contribution: you do not transfer it to anyone, you only license it;
* you have the right to submit it under the MIT License, as certified by your sign-off (see below).

Contributions that cannot be released under the MIT License will not be merged.

If your contribution includes third-party code, its license must be compatible with the MIT License.
Keep its original copyright and license notice, and mention it in the Pull Request description.

## Developer Certificate of Origin (DCO)

BlueBanquise uses the [Developer Certificate of Origin 1.1](https://developercertificate.org/) (DCO).
By signing off a commit, you certify that you wrote the contribution, or otherwise have the right to submit it under the project's license, as stated in the DCO.

To sign off a commit, add `-s` to your commit command:

```
git commit -s -m "My commit message"
```

This adds the following line at the end of the commit message:

```
Signed-off-by: Your Name <your.email@example.com>
```

Please use your real name and a valid email address.

Commits written by an AI agent are the one exception: an AI agent cannot certify the DCO, so it
never signs off its own commits. The maintainer who reviewed the work signs it off instead, and the
agent stays the author of the commit. The DCO check knows these AI authors and the maintainers who
can sign for them (`.github/workflows/dco.yml`).

Forgot to sign off? You can fix it before pushing again:

```
# Last commit only
git commit --amend --no-edit -s

# Last N commits of your branch
git rebase --signoff HEAD~N
git push --force-with-lease
```

## Contributing on behalf of your employer

If you contribute as part of your job, your employer may own the copyright of your contribution.
This is common, for example under French law for software written by employees.

In that case:

* make sure your employer allows you to contribute to BlueBanquise under the MIT License: your sign-off certifies it;
* commit with your work email address, so the origin of the contribution is clear;
* you may add your employer's copyright line in the header of new files you create, for example `Copyright (c) 2026 Your Company`.