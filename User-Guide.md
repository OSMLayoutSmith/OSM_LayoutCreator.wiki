## **OSMTracker Layout Creator User Manual**

Welcome! This guide will walk you through creating, customizing, and exporting your own layouts for the OSMTracker Android app using this web-based tool.

***

### **1. Understanding the Interface**

The interface is divided into two main sections: the **Main Panel** on the left, where you'll do most of the configuration, and the **Phone Mockup** on the right, which gives you a live preview.

![Main Interface](
<img width="1904" height="911" alt="image" src="https://github.com/user-attachments/assets/5401cc18-66bc-47a3-8450-56f56d6e8106" />

***
)
![Phone Mockup](
<img width="1604" height="8132" alt="osmlayoutsmith github io_OSM_LayoutCreator_(Samsung Galaxy S8+)" src="https://github.com/user-attachments/assets/ef052efc-035d-43ba-b853-fd25e63f1210" />
)

* **A. Main Panel:** This is your primary workspace. It contains fields for your layout's name, description, and README text. This is also where you'll manage languages, upload icons, and add or edit buttons.
* **B. Phone Mockup:** This area shows a live preview of how your layout will look and function on a device. It always includes default buttons for voice recording, taking a photo, and adding a text note.
* **C. Navigation Bar:** At the top, you'll find links for **Upload/Download settings**, **Documentation**, and **Contact** information.

***

### **2. Step-by-Step: Creating a New Layout**

Follow these steps to build a layout from scratch.

#### **Step 1: Define Your Layout's Information**

First, fill out the basic details for your layout in the main panel:
* **Layout Name:** This will be the name of your project and the final `.zip` file.
* **Download description:** This text will appear in the layout's metadata, giving users a brief summary.
* **README text (for GitHub):** Enter the content for the `README.md` file. This is useful for sharing your layout on GitHub.

#### **Step 2: Add Languages**

This tool supports creating multilingual layouts.
* Use the **Language** dropdown menu to select each language you want to support.
* Selected languages will appear as buttons in the grid below the dropdown. To remove a language, simply click its button in the grid.

#### **Step 3: Add Buttons**

Each button requires an icon.
1.  Click **Choose Icon** and select a `.png` image from your computer. A preview of the icon will appear.
2.  Once an icon is selected, the **+ Add Button** will become clickable.
3.  Click it and enter a name for the button when prompted. This name will be applied to all the languages you've added.
4.  The new button will now appear in the **Button List** and on the **Phone Mockup**.

#### **Step 4: Edit and Organize Your Buttons**

You can customize each button further.
1.  In the **Button List**, click the **Edit** button next to any item.
2.  A modal window will appear where you can:
    * **Change the Name:** Use the language dropdown within the modal to set a different name for the button in each language.
    * **Create a Subfolder:** Click the **Subfolder** button to turn the button into a new page (or sub-menu). This helps organize complex layouts.
    * **Delete:** Remove the button from the layout.

#### **Step 5: Download Your Layout**

Once you are satisfied with your layout, click the **Download Layout as .ZIP** button at the bottom of the main panel. This will generate a `.zip` file ready to be used with the OSMTracker app.

***

### **3. Advanced Options: Managing Layouts**

Clicking on **Upload/Download settings** in the navigation bar opens a configuration modal with powerful features for managing your layout files.

* **Download from GitHub:** This allows you to fetch an existing layout directly from a GitHub repository, making it easy to edit or build upon community-shared layouts.
* **Upload to GitHub:** After creating your layout, you can upload it directly to a GitHub repository to share with others.
* **Start from local ZIP:** If you have an existing layout `.zip` file, you can upload it here to continue editing where you left off.> 1. `![alt](url)`