# AutoScorm Global Files Pro Support

This repository is the public issue tracker for the paid Moodle plugin `repository_autoscorm_global`.

It also includes shared installation instructions for the **AutoScorm Professional Edition** bundle.

## Repository purpose

Use this repository for:

- Bug reports
- Feature requests
- Questions about behavior or configuration
- Compatibility feedback (Moodle, PHP, browser, hosting)

This repository does not contain source code.

## AutoScorm Professional Edition bundle

The Professional Edition is composed of three plugins:

- `repository_autoscorm_global` (paid)
- `repository_autoscorm_personal_pro` (paid)
- `block_autoscorm` (free, distributed through Moodle Plugins Directory)

Although paid plugins are published separately in Moodle Marketplace, they can be installed separately or together.

### Purchase and usage options

- `repository_autoscorm_global` can be purchased and used on its own.
- `repository_autoscorm_personal_pro` can be purchased and used on its own (with `block_autoscorm`).
- The complete 3-plugin setup is recommended when you want full functionality (both global and personal repository workflows in the same platform).

## Installation instructions (Professional Edition - recommended full setup)

Reference page: <https://www.abacotechnology.com/autoscorm-plugin-installation> (Professional edition section).

### Step 1 - Install repository plugins

1. Log in to Moodle as administrator.
2. Go to `Site administration -> Plugins -> Install plugins`.
3. Install `repository_autoscorm_personal_pro`.
4. Install `repository_autoscorm_global`.
5. Go to `Site administration -> Plugins -> Repositories -> Manage repositories`.
6. Ensure both repositories are enabled and visible:
- AutoScorm files (personal pro)
- AutoScorm global files

Note: Make sure `{moodle_dir}/repository` is writable by the web server user.

### Step 2 - Install block plugin

1. Go to `Site administration -> Plugins -> Install plugins`.
2. Install `block_autoscorm`.

Note: Make sure `{moodle_dir}/blocks` is writable by the web server user.
Note: `block_autoscorm` is required to use `repository_autoscorm_personal_pro`.

### Step 3 - Configure permissions

During installation, Moodle creates the role `Autoscorm users`.

Edit this role and allow these capabilities:

- `repository/autoscorm_personal_pro:view`
- `repository/autoscorm_global:view`
- `block/autoscorm:addinstance`
- `block/autoscorm:myaddinstance`

Path: `Site administration -> Users -> Permissions -> Define roles`

Then assign the role in System context to target users:

Path: `Site administration -> Users -> Permissions -> Assign system roles`

### Step 4 - Add block to dashboard

1. Go to `Site administration -> Appearance -> Default Dashboard page`.
2. Enable Edit mode.
3. Add block `AutoScorm`.
4. Place the block in the desired dashboard region.
5. Disable Edit mode and click `Reset Dashboard for all users`.

### Step 5 - Optional global media repository path

To use global shared media in `repository_autoscorm_global`:

1. Go to `Site administration -> Plugins -> Repositories -> Manage repositories`.
2. Open settings for AutoScorm global files.
3. Set `File system path` to a subfolder under `{moodledata}/repository` (example: `globalmedia`).
4. Ensure the folder exists and is writable by the web server user.
5. Upload media files (`.mp4`, `.mp3`, optional matching `.jpg`/`.png`) into that folder.

Teachers can then select those files from AutoScorm global in Moodle file picker.

## Before opening an issue

Please include:

- Installed plugin(s) and exact version(s)
- Moodle version and build
- PHP version
- Steps to reproduce
- Expected behavior
- Actual behavior
- Error messages and logs

## Security issues

Do not post security vulnerabilities in public issues.

Report them through a private support/security channel.

## Support scope

Support and triage happen in this repository.
Code changes are implemented in private repositories.
