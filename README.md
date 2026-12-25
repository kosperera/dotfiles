# `/dotfiles`

This repo include shell scripts for executing the bulk of the configuration I follow to set up my Mac's development environment to get me up-to-speed with the tools et al. so I can more quickly get back to _Chillin like Billin_.

### What's included:

| File                   | Description                                                                                                      |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `/terminals`           | Terminal.app themes (or profiles) I use.                                                                         |
| `install`              | Install cli tools, sdks, and apps I use.                                                                         |
| `update-os-settings`   | Configure macOS and the Terminal to be smarter.                                                                  |
| `/zshrc`               | Customizes Zsh and the prompt to be smarter.                                                                     |
| `/zshrc/.omz-yolo.zsh` | Familiar environment variables, aliases, helper functions, et al.                                                |
| `/git/.gitconfig`      | Git CLI (or `git`) configurations to specify my name and email, shortcuts, colors, and more.                     |
| `/git/.gitignore`      | Ignore macOS-specific and editor-specifics, taken from [@github/gitignore](https://github.com/github/gitignore). |

## Install

> **WARNING :bangbang:** Make sure you know what you are doing and use at your own risk!

1. First, run `xcode-select --install` to enable Command Line Tools.

2. Next, run `softwareupdate --install-rosetta` to enable Rosetta 2.

3. Download and install [Homebrew](https://github.com/Homebrew/brew/releases) and follow the post-installation instructions.

4. Generate a fresh SSH key, then add the public key to GitHub and Codeberg.

   ```bash
   ssh-keygen -t ed25519 -f ~/.ssh/id_ed25519 -C "the real kosala [plus] ssh [at] gmail [dot] com"
   ssh-add --apple-use-keychain ~/.ssh/id_ed25519
   pbcopy < ~/.ssh/id_ed25519.pub
   ```

5. Add the newly created SSH Key to Codeberg anad GitHub.

   ```bash
   # Verify
   ssh -T git@github.com
   ssh -T git@codeberg.org
   ```

6. Next, clone this repo. [^git_sm_tip1] Command Line Tools should install `git`, so we should be fine.

   ```bash
   mkdir Repos && cd Repos
   git clone --recursive --depth=1 git@codeberg.org:kosperera/dotfiles.git
   
   # Must be inside dotfiles repo.
   cd dotfiles
   
   # Verify (optional)
   git remote set-url --push origin git@codeberg.org:kosperera/dotfiles.git
   git remote set-url --add --push origin git@github.com:kosperera/dotfiles.git
   git remove -v
   
   # Pull submodules (optional).
   git submodule update --recursive --remote
   ```

7. Then, run `source ./update-os-settings` to make macOS and Terminal.app to be smarter.

8. Next, run `source ./install` to install nerd fonts, dev tools, cli tools, sdks, apps and the like.

9. Import Terminal.app theme from [/terminals](/terminals) folder, then change font to _JetBrains Mono Nerd Font 12pt_.

10. Restart the Terminal.app to [install and setup cli tools](.zshrc). Some of these changes require a logout/restart to take effect.

11. Sign into Zed and Visual Studio Code to sync settings, profiles, extensions et al.

14. Sign into `aws`.

    ```bash
    awsenv config
    # SSO session name (Recommended): Admin
    # Default client Region [None]: us-east-1
    # Profile name [AdministratorAccess-???]: Admin
    awsenv login Admin
    awsenv refresh Admin
    ```

15. Download Microsoft 365 with OneDrive from Microsoft site, then sign into activate license.

[^git_sm_tip1]: How to update (or pull) submodules in a git repo? _Answered by @ElectricRCAircraftGuy_. See https://stackoverflow.com/a/74470585 (StackOverflow)

## Useful Commands / Aliases

- `yolo` is to update and upgrade _Every Thuckin' Thing!_
- `dsprune` is to clean up unused containers, images, and volumes.
- `awsenv login <profile>` to authenticate AWS.
- `awsenv refresh <profile>` to export AWS credentials and refresh tokens.
- `serve <port>` to spin up a dead simple HTTP server.

## WOMM

Yep, it works on my machine and hopefully it does on your's as well but please don't hate me if it doesn't.

## Credit

Many of the customizations are taken from:

- [@elliottminns/dotfiles](https://github.com/elliottminns/dotfiles)
- [@kentcdodds/dotfiles](https://github.com/kentcdodds/dotfiles)
- [@mathiasbynens/dotfiles](https://github.com/mathiasbynens/dotfiles), and
- [@pawelgrzybek/dotfiles](https://github.com/pawelgrzybek/dotfiles)

## License

Copyright (c)​ 2026 Kosala (KP) Perera. All rights reserved.

The source code is licensed under the [MIT license](#MIT-1-ov-file).
