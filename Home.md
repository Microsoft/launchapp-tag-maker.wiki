LaunchApp Tag Maker allows you to create tags that can launch any apps available in store or installed on the phone. This project is a sample app supporting the wiki article [How to launch apps available in the store using NFC LaunchApp tag](http://www.developer.nokia.com/Community/Wiki/How_to_launch_apps_available_in_the_store_using_NFC_LaunchApp_tag#How_to_write_LaunchApp_content_into_a_NFC_tag).

## How to use the app

The app demonstrates how to use LaunchApp protocol with NFC tag for Windows Phone 8, which is explained in details in the wiki article [How to launch apps available in the store using NFC LaunchApp tag](http://www.developer.nokia.com/Community/Wiki/How_to_launch_apps_available_in_the_store_using_NFC_LaunchApp_tag#How_to_write_LaunchApp_content_into_a_NFC_tag).

If you want to create a LaunchApp for a specific app, then you need to obtain the application ID. There are two ways to get this ID:

* Visit http://www.windowsphone.com/store
* Navigate to the app list view, long press an app, click "share", choose any email account and copy the string after "`?appid=`" from the URL.

If you do not have any applications in mind, but just want to try this example app, a list of Nokia apps is provided for you to create tags for demo purposes.

## Application user interface

The "Introduction" page explains in brief what the LaunchApp Tag Maker is and how to use it. You can tap "Start" to navigate to the "Create Tags" page and start creating tags.

![Instructions page](https://github.com/nokia-developer/launchapp-tag-maker/raw/master/doc/wp_ss_20121209_0001.png)

The "Create Tags" page allows you to write a LaunchApp tag. By default, the Nokia Music app ID is used for tag creation. You can tap "write to tag" and then approach a writable NFC tag to write the LaunchApp tag. You can edit the app ID in the textbox in the top of the page. Or you can tap "tag for <nokia app>" to fill the app ID for <nokia app>, then click "write to tag" to create a tag. Please remember that textbox supports copy/paste. If you have copied the app ID from browser or email, you can easily paste it into textbox.

![Create tags page](https://github.com/nokia-developer/launchapp-tag-maker/raw/master/doc/wp_ss_20121209_0002.png)

If the tag you target does not have enough space for the payload, a note with a warning will be shown. You need to find another tag suitable for your payload size.

![Not enough space](https://github.com/nokia-developer/launchapp-tag-maker/raw/master/doc/wp_ss_20121209_0003.png)

If the tag is successfully written down, the the message below will be given

![Tag created successfully](https://github.com/nokia-developer/launchapp-tag-maker/raw/master/doc/wp_ss_20121209_0004.png)
