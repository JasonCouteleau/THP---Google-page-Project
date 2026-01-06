Hello ! for the exercices, i used a video that i found on YouTube to help me codding the page from scratch.
the link for the vids is here: https://www.youtube.com/watch?v=5EJWYUwOe3E
Since i've already done some code a some time ago (more than 6 month) with the same Openclassroom, it helped me
remembering a lot from it !


1 - HTML

The project here was to make a Google homepage.
I begin by adding the language of the page (in English) by using the line <html lang="eng">.
I've also made a folder named pics, for the images.


Next up we have the head page.

I just put a "!" in VSC to make a whole code with what i could now work.

The <title> line refers to the name of the page, that appears on your tab up on your browser,
so, i set it to "Google".

Next line we have the icon, that appears to the left of the tab page name.

And finally for the head, we have the sheet that link the css doc to the page.



In the body i placed <a header> to make all of the upper site inside it.
I made a <nav> since we gonna use thoses to navigate. 
Some <ul> to generate a list for the different things aswell as their links such as:
"About" "Store" "Gmail" "Images" "Apps (img)" and a "sign in" (button).


I then closed </ul> </nav> </header> and opened a <section> to make the middle part of the site.
First i made the title "h1" wich is Google. i used some <span> on every letters to gives them some colors
but using style="colo: #colorcode">.
I made some <div> to group the part below the colored "Google", and i give the div a class for the css.
Inside the first one i've searched, download, and put two images.
I made between the two images, a <input type="text"> tu make the search bar.
Second and last <div>, i made the <button> inside it, for the two button below the search bar.
I then closed </div> and </section>.

I opened a <footer>, inside it a <nav>, and inside the nav a <ul>.
I made an id for the two ul, on for the footer left, and one for the footer right.
Thn i listed everything that was on the bottom inside some <a> and their links like:
"Advertising" "Business" "How Search Works" "Privacy" "Terms" and "Settings".
And i closed everything, </ul> </nav> </footer> </body> and </html>.


2 - CSS


First i wanted to change the font and i found one on the video, so i put it in the css file to change it.

I then change the font of the Google on the middle to get the one like the original.
I also get rid of the margin that was automaticaly applied to the body, and change the size of the font.

Then i change the links color, make no underline, and make a margin to get more space and visibility.
I then made a underline that triggers when you hover the cursor

To get more space, i used a flexbox on the <nav>.
For the header i made a class on the header <ul> on the html page, and in css, i used flexbox, to center then
with a padding for the left and a margin for the right.

I then used "ul > a, ul > img" to select the "a" and "img" inside the ul to add them 0 for the top and bottom,
and 8px for the left and right.
After that i've added a shadow box for the app image when you hover it.

For the <section> i used flexbox to center it, and being displayed as a column, and also i added a margin
from the top to be more centered.

For the Google in the center, i change the font of it to be like the real one, and also change the size of it
to be bigger.

Next, i saw my icons were a bit crushed so i change their height, width, and added some margin too.
I then modify the input container with flexbox, width, height and added some border radius to be more round,
and also, i changed the color a little bit.
I also made a hover, to trigger a shadow around the box with the same border radius.
After that, i changed the input to be entirely clickable, have no border and no outline.

For the button i slightly changed the color, added some radius, margin, padding, and height.
I made a shadow box appear when you hover over them.

For the footer, i changed the background color, fixed the position, make it appear at the bottom (0),
and added a width to fit the bottom.
And lastly, i used the footer id i've done in html, to center the whole thing up with flexbox, margin, align and
justify !
# THP---Google-page-Project
