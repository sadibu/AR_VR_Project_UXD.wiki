In the beginning of the implementation phase, we searched for possible AR engines and decided to use the standard XR engine from Unity for mixed reality content.

5.1 BookCollection

In the first class “BookCollection” the books get created and you can assign the information which we defined in the other class to the books, like author, title, etc. It also assigns a star rating to the book.
In the second class “Book” we defined which parameters you can give your book. We already gave it more parameters than we used in the final game, for future improvements. Furthermore, there is the constructor which gets automatically called when you create an object, in this case a book. At last, you have a method which calculates the average rating of a book in case you have more different ones.

5.2 ImageRecognizer

In this class the actual AR part is happening - which means in this one the images get tracked with the help of the XR engine from Unity like mentioned before. In there all GameObjects are created which are either in the scene or in the UI and are partially appearing or disappearing.
The class thus contains all the methods that contribute to certain objects appearing or disappearing, depending on how you interact with the book. Furthermore, we implemented a method which is called every frame, and looks for touch input, so you can for example click on the stars so that the more detailed rating can appear.
In there we also implemented the step, that the information gets updated if the image you are trying to track is changing and that the information goes aways if the tracking gets lost.

5.3 RotatingBooks

In this class, we implemented the rotation of the stars, which you see if you scan the book. We decided on a smaller speed, so that the user doesn’t get too distracted by the movement, but that still something is happening.