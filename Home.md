# Notes on creating an interpolation tool
1. We want to interpolate from one camera position and display scene time to another camera position and display scene time.

2. Checking user/recordings/white cliffs of dover.osrectxt as an example, taking a "camera" line,
camera 1073.7 0.0553776 770081379.966 4002368.0463012 96499.4704563 4966105.2932419 0.4296178 0.6793493 0.5945727 0.0199097 27.81600189208984375 F Earth
which is
(type of entry, camera in this case) (time of the displayed scene) (time in the recording) (9 co-ords) and the Focus, Earth in this case.

3. First step - the time co-ordinates. The time step between lines seems to be unequal. Checking using a csv created by replacing space with comma and opening in Google sheets, we get (todo)  
