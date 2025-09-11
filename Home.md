# Welcome to the OSMTracker Layout Creator Wiki!

Welcome to the official wiki for the OSMTracker Layout Creator. This web-based tool is designed to help you create, customize, and manage layouts for the [OSMTracker](https://github.com/labexp/osmtracker-android) Android application.

Whether you're mapping specific features for OpenStreetMap or building a custom layout for your team, this tool simplifies the process without needing to manually edit XML files.

## Key Features

* **Visual Layout Editor:** A user-friendly interface to build your layouts, with a live preview that mimics the look and feel of the OSMTracker app.
* **Button Customization:** Add buttons, assign custom icons, and define OSM tags for each one.
* **Multi-Language Support:** Create layouts with button labels and descriptions in multiple languages from a single project.
* **Subfolder Organization:** Group buttons into subfolders (pages) for better organization and a cleaner interface.
* **Import & Export:**
    * **Download from GitHub:** Fetch existing layouts directly from GitHub repositories.
    * **Start from a ZIP:** Upload a `.zip` file to continue working on an existing layout.
    * **Export to ZIP:** Package your creation into a `.zip` file, ready to be deployed on your Android device.
* **GitHub Integration:** Upload your finished layouts to a GitHub repository to share them with the community.

## Getting Started

Creating a new layout is straightforward:

1.  **Layout Information:** Give your layout a name and a description. This information will be used in the metadata.
2.  **Add Languages:** Select the languages you want to support in your layout.
3.  **Add Buttons:** Upload a PNG icon, give your button a name, and add it to the layout.
4.  **Organize:** Edit buttons to assign them to subfolders, creating a structured and easy-to-navigate interface.
5.  **Download:** Once you're done, click the "Download Layout as .ZIP" button to get your packaged layout.

## Layout File Structure

When you export your project, the tool generates a `.zip` file with the following structure, which is compatible with OSMTracker:
* **`metadata/yourLayoutName.xml`**: Contains the layout's metadata, such as the name, author, and supported languages.
* **`yourLayoutName/`**: This folder contains all files related to the layout.
    * **`yourLayoutName_icons/`**: This is where all the custom icons you've uploaded are stored.
    * **`en.xml`, `es.xml`, etc.**: These XML files define the button structure for each language.
    * **`README.md`**: A text file with the description of your layout.