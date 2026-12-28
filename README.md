# apt.mopidy.com

This repo is the source for https://apt.mopidy.com, hosted at GitHub Pages.


## Installing packages from the repository

See https://apt.mopidy.com for usage instructions.


## Browsing the repository

The repository includes two automatically updated HTML documents listing
everything the repository contains:

- https://apt.mopidy.com/dists/
- https://apt.mopidy.com/pool/


## Running locally

You need [mise](https://mise.jdx.dev/). It installs [Zola](https://www.getzola.org/),
which builds the site. To serve the site at <http://127.0.0.1:1111/>, and
rebuild it when files change:

```sh
mise trust
mise run serve
```

To build the site into `public/`, run `mise run build`.

The packages and indexes are in `static/pool/` and `static/dists/`. The
`/pool/` and `/dists/` pages list them.


## Adding or updating packages

1. Build the package in a clean environment for the proper dist, for example
   using a tool like `sbuild -d bookworm *.dsc`.

2. Copy the build result (`*.deb`, `*.buildinfo`, `*.changes`, `*.dsc`, orig
   and debian tarballs) to this repo in the `reprepro/incoming/$dist/`
   directory, where `$dist` is e.g. `bookworm`.

3. Run `mise run reprepro processincoming $dist`, where `$dist` is e.g.
   `bookworm`. This signs the archive, see [Signing key](#signing-key).

4. Commit the changes to Git, and push to GitHub to make the changes public.


## Signing key

The archive is signed with the key
`9E36464A7C030945EEB7632878FD980E271D2943`. The private key is in the Mopidy
1Password account, in the document `mopidy-archive-signing-key` in the vault
`apt.mopidy.com`.

`mise run reprepro` runs `reprepro` with the arguments that you give it. It gets
the key from 1Password with the
[1Password CLI](https://developer.1password.com/docs/cli/), and imports it into a
temporary keyring in `$XDG_RUNTIME_DIR`. It deletes the keyring when `reprepro`
stops.


## Deploying changes

To update https://apt.mopidy.com, make changes to the source, commit, and
push to `git@github.com:mopidy/apt.git`.

That's it.
