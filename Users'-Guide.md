When opening the application you will be brought to this start screen:

![Open Screen](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/openScreen.png)

The settings button when clicked slide-toggles the settings options which must all be filled before you can progress further:

![Settings](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/settings.png)

The log button when clicked slide-toggles a log of recent debugging information:

![Log](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/log.png)

*This field is not necessary if you are wanting to load a previously created neural network.*

First, we must click the browse button next to the label "Photos Directory" in the settings to browse to the folder holding your training images. (You may also manually enter the directory in the input field)

At this time, images **must** be .jpg (.png support planned in a future release)

The names of the directories and files must have no spaces in them and directory must be in this format:
(file names do not need to be in any specific format)

```
--training_images_folder
----category1
------imageOfCategory1_001.jpg
------imageOfCategory1_002.jpg
------imageOfCategory1_...
----category2
------imageOfCategory2_001.jpg
------imageOfCategory2_002.jpg
------imageOfCategory2_...
----category...
```

![Train Tree](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/trainTree.png)

Next, we must select where to save the neural network's files and bottlenecks using the browse button next to the label "TF Files Directory" (standing for TensorFlow Files Directory). (You may also manually enter the directory in the input field)

If you are wanting to create a new neural network, select an empty folder; if you are wanting to load a previously created neural network select the folder you selected last time in this step that holds your TensorFlow files.

Again, the names of the directories must have no spaces in them.

This is what a folder looks like after a neural network is created in it:

![Neural Network Files Tree](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/nnTree.png)

If the previous steps are successful you should now see a new option appear: "Start TensorBoard"

![Start TensorBoard](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/startTensorBoard.png)

Click on start TensorBoard to begin monitoring for the neural network. You can read more about TensorBoard [here](https://www.tensorflow.org/programmers_guide/summaries_and_tensorboard).

You are now able to view TensorBoard by going to: [localhost:6006](http://localhost:6006/)

*This feature currently only works on Linux (Windows support planned in a future release)

When you click this button you might notice this image:

![Loading](https://github.com/Matrix-Guy/ez-nn/blob/master/img/loading.gif)

This .gif signifies that the application is attempting to load something. There is currently no hang detection so if you are suspicious of the status, check the log for more information.

Once TensorBoard has been completed the loading animation will go away and you will be greeted with additional options:

![TensorBoard Running](https://github.com/Matrix-Guy/ez-nn/blob/master/docs/tensorboardRunning.png)