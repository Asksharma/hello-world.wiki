1. While importing a Maven project in eclipse, Seeing below Error in Eclipse Project 
  "cms-web-test already exists
  Add a version or custom suffix using "Name template" in "Advanced" settings"

Make sure you don't have project with same name already imported in eclipse.So Deleting old with fix this issue.

2.If you test automation project is created as Module in main application(like cms) then its take long time in Eclipse to build & validate complete project.To avoid all these you do below-
      1. Go to Eclipse>Project & Disable Build Automatically. After this project will not be build everytime you make 
        changes in test project.
      2. Select not required Project, right click & Close Project. 


