#### Naming #########################################################

See [[Extensions Naming]].
Determine for yourself:
- Package Type: yii2 extension, hisite/hipanel plugin, site/api
- Package Name
- Package Title
- Namespace

#### README ##########################################################

Be minimal: title, shortest possible description and link to Wiki.
Put all you want to say to wiki. DRY.

#### LICENSE ########################################################

Only thing to change is first line. Variants:
- yii2 extension: This Yii 2 extension is free software.
- hipanel plugin: The HiPanel and its modules are free software.
- other plugin: The $project, HiPanel and its modules are free software.

#### .gitignore #####################################################

Just copy.

#### composer.json ##################################################

Thoroughly look through example.
All the data must be filled with thought!

### Folders and files

Think of staying small - without subfolders.
Edit your files. And git it:

```sh
git init
git add .
git commit -am inited
```

#### GitHub #########################################################

Be sure to put name and title exactly as you determined.

```sh
git add .
git commit -am inited
git remote add origin git@github.com:hiqdev/yii2-higrid.git
git push -u origin master
```

Write documentation to Wiki. For the moment we are using GitHub Wiki.
Don''t forget to mention that the project is the part of HiPanel or something.

#### Packagist ######################################################

Add and setup hook to autoupdate.

#### HiQDev site ####################################################

Url on the site going to be:
https://hiqdev.com/package-name

