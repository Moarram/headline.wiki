To install Headline, download the `headline.zsh-theme` file and source it in your `~/.zshrc`. This can be done in a variety of ways.

## Standard Install
Clone the repository.
```
git clone https://github.com/moarram/headline.git
```

In your `~/.zshrc`, source the `headline.zsh-theme` file in the repository.
```
source your/path/to/headline.zsh-theme
```

## [Oh-My-Zsh](https://github.com/ohmyzsh/ohmyzsh) Install
Clone the repository into your themes directory.
```
git clone https://github.com/moarram/headline.git $ZSH_CUSTOM/themes/headline
```

Create a symlink to the theme (optional).
```
ln -s $ZSH_CUSTOM/themes/headline/headline.zsh-theme $ZSH_CUSTOM/themes/headline.zsh-theme
```

Set the theme in your `~/.zshrc` with `ZSH_THEME="headline"` (or with `ZSH_THEME="headline/headline"` if you didn't symlink).

## [Antigen](https://github.com/zsh-users/antigen) Install
Add the following line to your `~/.zshrc`.
```
antigen bundle moarram/headline@main
```

## Other Installs
I haven't tested with other frameworks. If you have success with another install method, let me know so I can add it here.
