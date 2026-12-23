# Homebrew

Homebrew command cheatsheet. Many of these depend on the contents of
[Brewfile](../Brewfile).

List all dependencies present in Brewfile:

```sh
brew bundle list
```

Check if all dependencies present in Brewfile are installed:

```sh
brew bundle check
```

Install and upgrade all dependencies present in Brewfile:

```shs
brew bundle install
```

Uninstall all dependencies not present in Brewfile:

```sh
brew bundle cleanup
```

Append a dependency to Brewfile:

```sh
brew bundle add <package>
```

Remove a dependency from Brewfile:

```sh
brew bundle remove <package>
```

List all dependencies currently installed via homebrew:

```sh
brew list
```

List all applications (casks) currently installed via homebrew:

```sh
brew list --cask
```

List all packages currently installed via homebrew:

```sh
brew leaves | column
```

List all package dependencies currently installed via homebrew:

```sh
brew deps --formula --for-each $(brew leaves)
```

Install a package or application:

```sh
brew install <package>
```

Uninstall a package:

```sh
brew uninstall <package>
```

Uninstall an application via mole (removes extra files owned by the app):

```sh
mo uninstall <application>
```

