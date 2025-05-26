## `Perl::Tidy` to the rescue

While perfect code formatting isn’t strictly essential, it goes a long way in making code easier to maintain and more pleasant for teammates to work with. Inconsistent formatting can lead to confusion and mistakes—even if the logic is sound. Fortunately, there are tools that can help automatically format your code for consistency.

One popular option is the Perl module [Perl::Tidy](https://metacpan.org/pod/Perl::Tidy). It allows you to define your preferred formatting style using a configuration file called `.perltidyrc`.

If you’re contributing to *Control Nest* projects, it's recommended to use the official [.perltidyrc](https://github.com/keepcoding-tech/ctrl_nest/blob/master/.perltidyrc) from the Control Nest GitHub repository. This ensures all contributions follow the same style guidelines, and you can adopt this configuration for your own projects as well.

### Installing and Using Perl::Tidy

> **Recommended:** the `Perl::Tidy` module is installed automatically when you run `carton install1`

You can find more details on setting up dependencies [here](https://github.com/keepcoding-tech/ctrl_nest/wiki/Clone#install-dependencies).

<br />

Alternatively, you can install `Perl::Tidy` globally using:

```bash
cpanm Perl::Tidy
```

### Tidy Your Source Files

1. **Format files in place and keep backups** (`.bak` extension will be added to original files):

```bash
carton exec -- perltidy -b <sourcefile(s)>
```

2. **Format files in place and remove backups if successful**:

```bash
carton exec -- perltidy -b -bext=/ <sourcefile(s)>
```

## Auto-format on Save in VSCode

You can configure *Visual Studio Code* to automatically format your Perl files when you save them.

#### Steps:

1. Install the **Run on Save** [extension](https://marketplace.visualstudio.com/items?itemName=emeraldwalk.RunOnSave).

2. Add the following configuration to the end of your `settings.json`:

```json
"emeraldwalk.runonsave": {
  "commands": [
    {
      "match": "\\.(pl|pm|t)$",
      "cmd": "carton exec -- perltidy -b -bext=/ ${file}"
    }
  ]
}
```

With this setup, `perltidy` will automatically format your Perl files every time you save them, using the specified command.