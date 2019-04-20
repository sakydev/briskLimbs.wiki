This document will explain basic flow of Addons in BriskLimbs and we'll build a simple addon to say hello to users on website.

### Table of contents
- [Why build addons](#why-build-addons)
- [Addon hooks](#addon-hooks)
- [Addon triggers](#addon-triggers)
- [HelloWorld Addon](#helloworld-addon)

### Why build addons 
Addons are small bundles of functionality that can be added on top of BriskLimbs core features. There are multiple benefits of developing new features using addons instead of making changes to the core.

- Easy for users to enabled or disable specific functionality
- Core bugs are easy to debug and if a an addon breaks, you can quickly restore site by simply disabling it
- They are easier to developer and maintain 

### Addon Hooks
Hooks are functions that can be registered for using in Twig templates. Addon hooks are optional because BriskLimbs supports a global hook function "hook" for calling any PHP function in Twig templates but it is better if you manually register addon hooks for better code readability. Here is [how to register addon hook in BriskLimbs](https://github.com/briskLimbs/briskLimbs/wiki/Class:-Addons#addHook)

### Addon Triggers
Addon triggers are location throughout BriskLimbs Skin where you can inject functionality directly from your Addon without making changes to skin files. You can also request values to be returned from these locations. These are currently supported locations.

- admin_videos_actions_top
- admin_videos_actions_bottom
- admin_users_actions_bottom
- admin_users_actions_top
- user_videos_actions_top
- user_videos_actions_bottom
- head_start
- head_end
- navbar_before
- navbar_after
- body_before
- body_after
- footer_before
- footer_after
- footer_start
- footer_end
- all_sidebars_top
- all_sidebars_bottom
- watch_sidebar_top
- watch_sidebar_bottom
- browse_sidebar_top
- browse_sidebar_bottom
- channel_sidebar_top
- channel_sidebar_bottom

Here is [how to add addon trigger in BriskLimbs](https://github.com/briskLimbs/briskLimbs/wiki/Class:-Addons#addtrigger)

### HelloWorld Addon
Now that you have basics under the belt, we are ready to get started with building a little addon of our own. Here is what this addon will have.

- A database table to store welcome message
- An admin menu which links to an admin page to update welcome message
- Display message via Hook
- Display message via Trigger

##### #1. Create directory
The first thing we need to do is create a new directory under "addons" and name it "helloWorld". You can name it anything you like but let's stick with this tutorial. 

An addon is required to have a minimum of three files for it to function. These files are

- plugin.json: core information of addon
- mainfile.php: (in our case helloworld.php): file that will be required for addon to run
- install.php: file that runs on installation to create database tables etc.

##### #2. Create `plugin.json`
Now Go ahead and create `plugin.json`. This file contains core information of addon. Here is what our file is going to look like.

```
{ 
  "name" : "hello_world",
  "display_name": "HelloWorld",
  "file": "helloworld.php",
  "author": "Your name",
  "autor_website": "https://your_website.com",
  "date": "year, month, date",
  "description": "This addon says hello to website users",
  "version": "1.0",
  "state": "Stable"
}
```
The required fields out of all these are `name`, `display_name` and `file`. 
##### #3. Create `helloworld.php`
Now create `helloworld.php` and paste following code in it.

```
$addons = new Addons();

define('HELLOWORLD_CORE_PATH', __DIR__);
define('HELLOWORLD_CORE_NAME', basename(HELLOWORLD_CORE_PATH));
$pages = HELLOWORLD_CORE_NAME . '|pages';
$menu = array(
  'hello_world' => array(
    'display_name' => 'HelloWorld',
    'sub' => array(
      'Edit Message' => $pages . '|edit.php'
    )
  )
);

$addons->addMenu($menu);
```