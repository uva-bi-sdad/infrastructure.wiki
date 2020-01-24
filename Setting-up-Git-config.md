```
git config --global user.name myname
git config --global user.email computingid@virginia.edu
git config --global github.user gh_login
git config --global github.token gh_personal_access_token
```

`touch ~/gitignore_global`

```
# RStudio
.Rproj.user
.Rhistory
.RData
.Rprofile
# Julia
Manifest.toml
build
```

`mv gitignore_global .gitignore_global`

`git config --global core.excludesfile ~/.gitignore_global`