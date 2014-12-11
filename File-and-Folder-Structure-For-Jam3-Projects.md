```
.gitignore
.yorc
.editorconfig

index.js
README.md
GruntFile.js
package.json

/lib

    /framework/
	   index.js // setting up bigwheel
       routes.js // required by /framework/index.js defines routes
    
	/model/
		index.js // this will export an object with model objects that
        		 // correspond to routes
        
    /templates/
    	index.js // this will export an object with template strings that 
        		 // correspond to routes
        
        // in yo man config: templates: [ 'hbs', 'ear', 'vue' ]
    	Landing.hbs
        Landing.ear 
        Landing.three
        
    /sections/
    	Landing.js
        About.js
        
    /ui/
    	/global/
    	/landing/
        /about/
        
	/less/
    	main.less // main.css 
        reset.less // browser reset codes
        global.less // contains global variables for less
        fonts.less // contains code to import fonts
        
        /sections/
        	/Landing/
		    	index.less
            /About/
		        index.less
/test/
/tasks/
/app/
	index.html
	bundle.js
	main.css
    
    /assets/
    	/json/
    	/images/
        /video/
        /etc/
```