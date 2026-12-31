# sensus-glance-pictures

The pictures of [Glance](https://github.com/hex/sensus-glance), an app for the head unit of a Volvo with Sensus. On an IHU 3.2 with internet the app gets them from here by itself, and there is nothing to do.

Without internet, or on another unit, they can come from a USB stick:

1. On this page, choose **Code**, **Download ZIP**, and unzip it.
2. Rename the folder to `Glance-pictures` and copy it to the stick, not into another folder.
3. Put the stick in while Glance runs. The app looks for the folder every ten seconds and copies the files that it still needs.

The 34 files are 42 MB together. Keep their names: the app finds each file by its name, and checks its SHA-256 before it uses it.

## Licence

These pictures are not under the MIT licence of the app. Image models made them from pictures in Volvo's own configurator, and the design, the name and the badge they show are Volvo's. This is a hobby project: Volvo has nothing to do with it and has not approved it.
