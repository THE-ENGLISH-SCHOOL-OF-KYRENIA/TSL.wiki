Obviously, the main problem that programmers have when they first join any kind of project is the understanding of its structure. Here we will try to clarify how our project is structured so that you can adapt to it and spend less time randomly opening different folders<br><br>

<h3>Root folder</h3><br>
This folder contains res, www, readme, config, a esk_tsk_key and package.json<br>
If you are impatient and just want to start coding you should be interested just in the www folder.<br>
    res - icons and splash images for both Android and iPhone devices.<br>
    www - source code <br>
    Readme - this is just the statement of our aims and a general description of the app<br>
    config - commands for PhoneGap build.<br>
    esk_tsl_key - this is an android key that secures our app from being distributed by unscrupulous people<br>
    package.json - contains keywords, the version number and the author/company name<br><br>

<h3>www</h3><br>
index.html - core/heart/center of our app. This is the first page that the user sees. <br>
English Branch - this folder contains all HTML and complementary files for the English speaking users<br>
Turkish Branch - files are mainly the same the only difference is the language of THE instructions<br>
CSS - many pages have their own CSS files but some don't. This folder also contains general CSS files used  by several pages simultaneously (e.g., general_contour) this approach helps to avoid the repetition of the same lines over and over again.<br>
JS - Exactly the same situation as with CSS the only difference is that this time we have .js files rather than .css files
Images - contain all kind of images for the app: gestures, clip arts and backgrounds.
