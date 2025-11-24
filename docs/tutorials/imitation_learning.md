# Imitation Learning Policy


Imitation learning is a type of machine learning where a model is trained to imitate the behavior of an expert. In this case, the expert is the driver of the car. The model is trained to imitate the behavior of the driver by learning from the dataset collected from manual driving.

This tutorial will guide you through the process of training an imitation learning policy using a dataset collected from manual driving. The main steps are: 

1. Collect a dataset of expert driving demonstrations suitable for training a policy. 
2. Process the data to create individual training examples.
3. Train a neural network to imitate the behavior of the expert.
4. Deploy the trained network on the autonomous vehicle and evaluate the policy's behavior.


## Learning Objectives
- Students can collect a dataset of expert driving demonstrations suitable for training a policy.
- Understand data processing to transform the recorded data into data suitable for training a policy.
- Gain hands-on experience with the neural network training process.
- Learn how to roll out the trained policy on the autonomous vehicle and evaluate the policy's behavior.

## Tutorial Steps

We will use behavior cloning to train an imitation learning policy.

In particular, we are going to train a neural network to approximate the behavior of the driver. The neural network will take as input a short sequence of camera images and output vehicle velocity and steering angle commands.

We will record data by having an expert demonstrator (you) drive the car around while recording images and joystick commands. 

The process of behavior cloning will teach the neural network to imitate your commands given the images as input. For example, imagine as you drive the car around that all you can see is the image from the camera. How would you control the car? This is what we will be teaching the neural network. 

This process requires several careful considerations. First, the car will only be able to approximate the behavior that _it has seen_. That is, if it sees a new image, unlike anything it's seen before, it won't know what to do and could output a command that seems random. This is the problem of "out of distribution" data. The new image is outside of the distribution of images that the policy has seen during the training process. Second, how well you control the car will determine how well the policy can drive. For example, if you are training a policy that is intended to drive straight down a sidewalk, but you weave back and forth across the edges of the sidewalk during your recording, the car will learn to weave back and forth across the edges of the sidewalk as well.


### 1. Data Collection

The process used to collect your dataset and the specific properties of the data will make a large difference in the performance of your policy.  Therefore, you should read through this tutorial before beginning the data collection process. The data you collect will define the cars behavior.

1. Start the `record_sensors` tmuxinator configuration on your car via ssh or the GUI.

- The gui will show "REC" followed by a red square in the center of the screen when the recorder is running, but not saving data. To toggle recording press the red circle on your joystick.

2. Drive the car around the track. 

### 2. Data Processing

When we recorded our data, it was saved continuously, as it was published by the sensor nodes and received by the recorder. We now need to process this _continuous_ data and transform it into individual training examples that can be used during neural network training. We will also apply data cleaning during this step to remove any data that is not relevant or is incorrect.

There are many choices to be made when transforming the recorded data into training examples, including:
- The data sampling rate
- How data is combined
- What data is extracted for 

Our data was recorded as rosbag files. We will use the AV Imitation Annotator to transform the rosbag files into individual training examples.

Load the tool on the car by running:

```bash
ros2 run av_imitation start_webapp
```

Then in the browser on your computer, navigate to [http://10.1.0.112:5000](http://10.1.0.112:5000).

There are 3 steps in the data processing pipeline corresponding to the 3 tabs: Bags, Dataset, and Visualize.

1. In the Bags tab, you will see a list of rosbag files that were recorded on the car. 

![aia_bags.png](../img/aia_bags.png)

Clicking on a rosbag file will allow you to preview the recorded data.

Playing back the bag will allow you to view the recorded data and see what parts will be included in the dataset. The sections of the timeline marked in red are times when the L1 trigger was not depressed, and therefore will not be included in the dataset.

You can enter any comments in the metadata texbox.

In the Process Bag section, select the image processing options and then click "Start Processing" to extract the images and the actions from the rosbag file and save them as individual images in the dataset directory.

2. The Dataset tab will allow you to compile the extraced data into a dataset suitable for training a policy. Choose the sampling rates and duration of each example before and after the current timestep. Then click "Generate Dataset" to create the dataset. This will create a metadata file which references the images and actions in the dataset directory.

![aia_datasets.png](../img/aia_datasets.png)

3. The Visualize tab will allow you to visualize the dataset and check for any issues. You can select a dataset and click "Visualize" to view the dataset.

![aia_annotate.png](../img/aia_annotate.png)

### 3. Neural Network Training

> Note: Neural network training can take some time. Instead of trying to train the network with a single battery, plug in your Jetson Orin into the wall via a power adapter so it can stay on while training.

Now, train the policy inside the container for 1 epoch with a batch size of 4, to test if the training process works:

```bash
python3 src/av_imitation/av_imitation/src/main.py --model mlp --dataset outdoor_v1 --epochs 1 --batch-size 4
Starting experiment: 20251124_145208_mlp_outdoor_v1
Using device: cuda
Loading dataset...
Input Channels: 27
Output Steps: 2
Epoch [1/1] Train Loss: 0.0120 Val Loss: 0.0182
Saved best model to /home/orin/roboracer_ws/data/experiments/20251124_145208_mlp_outdoor_v1/models/best_model.pth
Training finished.
```

