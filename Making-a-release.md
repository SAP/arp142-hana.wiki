Steps:
- Insure everything is checked in.
- Tag the release
- GH Actions CI build automation
- Publish release


## Insure everything is checked in
Don't leave anything behind. In the example below, not all the changes were pushed upstream.

```console
$ git stat
On branch master
Your branch is ahead of 'origin/master' by 2 commits.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean
```

## Tag the release
Create a signed tag in the local repository.
The tag sets the version

Follow the Fedora Versioning https://fedoraproject.org/wiki/Package_Versioning_Examples convention

```console
$ git tag -s v2011.1 -m 'Signed v2011.1 tag.'
$ git tag -l "v2011.*"
v2007.1
v2009.1
v2009.2
v2011.1
```

Push the tag to the origin.

```console
$ git push origin --tags
```

valid tags
- v2011-0.1.beta
- v2011-0.2.beta
- v2011-0.3.rc1
- v2011-0.4.rc2

- v2011-1   (published release)
- v2011-2   (patch on published release)

## GH Actions CI build automation

- adjusts version number and date in relevant files
- creates rpm and tgz files
- creates hashes for the tarball and sign with gpg
- drafts a new release at github release page
- uploads rpm/zip file to release page


## Publish release
https://github.com/SAP/arp142-hana/releases

- Release title: v2011-1
- Description: release notes & link to Milestone

- Publish
