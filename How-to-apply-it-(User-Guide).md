## Creating a new user
There are 3 types of users:
- Readers can view and download files.
- Writers can view, download, upload, edit and delete files.
- Admins can perform all operations on files and also manage (i.e. create, edit, delete) users.

To create a new user, you have to login with an Admin account. Per default, there is the standard admin user "Salomon", which initially does not need a password. After login, you need to select "Users" in the "Display" select box in the menu bar (this option is only available for Admin users). Then you can click on the "+" icon in the menu bar to open the "Details of new User" dialog. In this dialog, you can type in the user name and password (incl. repetition), select the role and optionally select a user avatar. After clicking on "Save", the new user gets created and is directly visible in the user list.

## Hosting a new file
To upload a new file, you need to login with a Writer or Admin account. There is a standard writer account "Pete", which initially does not need a password. After login with a writer account, you can click on the "+" icon in the menu bar to open the "Details of new File" dialog. (When logged in with an Admin account, you have to make sure that "Files" is selected in the "Display" select box in the menu bar.) In the file upload dialog, you can select a file from your local file system and give it a name and an optional description. (The "immediately active" flag is not relevant for new files, see "Switching between file versions" below for more details.) After clicking on "Save", the file gets uploaded and is directly visible in the file list.

## Viewing files
There are 3 different layout types:
- In the list layout, all files are displayed below each other, with the action icons (download, edit, ...) shown left to the file name in the same line. Details of a file can be seen in a tooltip when hovering over the file name.
- In the table layout, the files are also displayed below each other, but in a table format, where all details of the files are directly visible. It is also possible to use the table column headers for sorting. The action icons are not directly accessible, but appear in a popup when the "open action menu" button for a specific file is clicked.
- In the tiles layout, the files are displayed in a grid layout with up to 5 tiles per row. Within each tile, a preview of the respective file (e.g. text or image, depending on the file type) can be seen. The action icons are directly accessible on the left side of each tile, displayed below each other. A tooltip containing the file details appears when hovering over the file name or preview.

## Switching between file versions
For uploading subsequent versions of the same file (by re-selecting a file in the "Edit" view, which can be accessed by clicking on the "Edit" action icon for a file), there are 2 things to consider:
- When in the "Edit" view, you can directly set the check box for "Immediately active". Then, the new file version directly becomes the active version of the file after clicking on "Save". Otherwise (if "Immediately active" is not checked), the old file version will stay active for the moment. "Active" in this context means that this is the version that will be targeted by all viewing and downloading actions for the file.
- When clicking on the "Show history" action icon for a file, a list containing all previously uploaded versions of the file is displayed. In this list, it is possible to change which of the file versions should be the active version.

## Downloading files
Files can be downloaded in 2 ways:
- manually: after login with a user (all user types) by clicking on the "Download" action icon in one of the file layouts.
- automatically: from another application. Details about the integration with another application are given in the [Architectural Guide](How-it-is-designed-(Architectural-Guide)).