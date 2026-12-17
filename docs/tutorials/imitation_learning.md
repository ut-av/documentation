# Tutorial 5: Imitation Learning Policy (Behavior Cloning & GPU Training)

- **Sense–Plan–Act Classification:** `Slot: Sense → Act` | `Span: 3 (End-to-End)` | `Regime: Behavior Cloning (+ Extra Credit EC1: DAgger)`
- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 5`** tab.

Imitation learning is a type of machine learning where a model is trained to imitate the behavior of an expert. In this case, the expert is the driver of the car. The model is trained to imitate the behavior of the driver by learning from the dataset collected from manual driving.

This tutorial will guide you through the process of training an imitation learning policy using a dataset collected from manual driving. The main steps are:

1. Collect a dataset of expert driving demonstrations suitable for training a policy.
2. Process the data to create individual training examples.
3. Train a neural network to imitate the behavior of the expert.
4. Deploy the trained network on the autonomous vehicle and evaluate the policy's behavior.

## Prerequisites

- Ensure that you've calibrated your car and gotten the [Navigation Stack](navigation.md) working, including building the workspace on the car with `scripts/build`. Data collection and rollout are airfield plans, and their panes launch from that shared build. Plain `scripts/build` only compiles the navstack packages, so also build the ones this tutorial adds: `scripts/build av_recorder leg_detector av_imitation`. (A pane compiles a missing package the first time it starts, so skipping this still works, just with a slow first launch.)
- The `av_imitation` image must include the GPU ML stack (torch, onnxruntime, tensorboard). On a migrated car, `airfield package build av_imitation` installs it; confirm with `airfield package shell av_imitation` and `python3 -c "import torch; print(torch.cuda.is_available())"`, which should print `True`.

> Airfield requires a workspace that has been migrated to it. Check for a `plans/` folder and the `scripts/build` file in `~/roboracer_ws`. If your car has a `tmux/` folder and a `container` script instead, it is still on the older layout and you should follow the fallback instructions below. The full airfield reference for this workspace is the [Airfield](../tools/airfield.md) guide.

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

The nodes for recording are configured in the `record_sensors` plan: the recorder, the camera, the leg detector, the lidar, the vesc driver, the joystick, the robot description, the on-car GUI, and the VNC desktop. Launch it from the GUI on the car or ssh into your car and run:

```bash
cd ~/roboracer_ws
airfield project up record_sensors
```

> There is no container shell to enter first. Each pane starts its own container from the package image it names, and the recorder, camera, and driver nodes are already installed in them.

The GUI will show "REC" followed by a red square in the center of the screen when the recorder is running, but not saving data. To toggle recording press the red circle on your joystick.

Drive the car around the track. The `.db3` (SQLite3) rosbags are written to `~/roboracer_ws/data/rosbags/` on the car, which persists across container restarts.

When you are done recording, tear the session down:

```bash
airfield project down
```

!!! success "Lab Notebook — Data Collection Protocol"
    Document where and how you recorded your demonstrations (track geometry, lighting, total duration, number of bags), and explain what **causal observation–action separation** means when training from camera images.

> Always shut down with `airfield project down` rather than closing the tmux session, so the containers stop with it and the camera, lidar, and VESC serial port are released. After a hard crash or power loss, add `--prune` to sweep any leftover containers.

??? note "An alternative: record with tmuxinator"

    The car previously started the recorder from a tmuxinator configuration inside the container shell. This flow still works if airfield is unavailable, and it is the only flow available on a car that has not been migrated. The recording indicator and joystick toggle are unchanged.

    ```bash
    cd ~/roboracer_ws
    ./container shell
    cd ~/roboracer_ws/tmux/record_sensors/
    tmuxinator
    ```

### 2. Data Processing

When we recorded our data, it was saved continuously, as it was published by the sensor nodes and received by the recorder. We now need to process this _continuous_ data and transform it into individual training examples that can be used during neural network training. We will also apply data cleaning during this step to remove any data that is not relevant or is incorrect.

There are many choices to be made when transforming the recorded data into training examples, including:

- The data sampling rate
- How data is combined
- What data is extracted for

Our data was recorded as rosbag files. We will use the AV Imitation Annotator to transform the rosbag files into individual training examples.

While the commands here can be run on the car, it is much better to copy the data to a more powerful machine and run the data processing there.

In order to get the data from the car onto your assigned **UTCS GPU lab machine** (the primary training host—do **not** train large CNNs on the car unless using the fallback below), use `rsync` into `/var/local/$USER/data/` so you do not exceed your UTCS `$HOME` disk quota:

```bash
# Run on your assigned UTCS lab machine (NOT the car)
mkdir -p /var/local/$USER/data/rosbags
ln -sfn /var/local/$USER/data ~/roboracer_ws/data
rsync -avP utavXX@utavXX:roboracer_ws/data/rosbags/ /var/local/$USER/data/rosbags/
```

> Note that the `utavXX` hostname works whenever WireGuard is connected. Also verify `~/roboracer_ws/.air` mounts `/var/local/$USER/data` (or `~/roboracer_ws/data`) so the container sees your bags.

Once you've copied the data from your car to your lab machine, pull the latest `roboracer_ws` (which includes the `dependencies/x86_64/torch.yaml` CUDA PyTorch recipe) and start the AV Imitation Annotator webapp.

The webapp runs in a container that only sees `~/roboracer_ws/data` if your lab machine's `.air` file shares that folder in. See [The `.air` file](../tools/airfield.md#the-air-file), and keep its `~/roboracer_ws/data` line (plus `/var/local/$USER/data` if symlinked). Without it the Bags tab is empty.

!!! tip "On a UTCS lab machine, override the base image"
    The workspace `airfield.yaml` pins a container base image built for the car's Jetson (`roboracer/l4t-jazzy:r39.2.1`), and `av_imitation` inherits it. That image only exists on the cars, so on an `x86_64` lab machine add a base image line to `~/roboracer_ws/packages/av_imitation/airfield.yaml`:

    ```yaml
    base_image: osrf/ros:jazzy-desktop
    ```

    This file belongs to the course's `av_imitation` repository, so don't commit the change, and don't copy it to the car. Undo it with `git -C ~/roboracer_ws/packages/av_imitation checkout airfield.yaml`. With `dependencies/x86_64/torch.yaml` present in `roboracer_ws`, `airfield package build av_imitation` installs CUDA-capable PyTorch on your lab machine's GPU.

    On UTCS lab machines, also configure Apptainer and `/var/local` temp/cache paths (`AIRFIELD_CONTAINER_ENGINE=apptainer`, `AIRFIELD_TORCH_INSTALL_TARGET=gpu`); see [UTCS Linux Lab Machines (Apptainer & Podman)](../tools/airfield.md#utcs-linux-lab-machines-apptainer-podman).

On your development machine, start the webapp through airfield:

```bash
cd ~/roboracer_ws
airfield package cmd av_imitation -- ros2 run av_imitation start_webapp
```

> Note: The webapp binds to port `5000` (`debug=False` by default); run it on a trusted lab/local network or tunnel it over SSH (`ssh -L 5000:localhost:5000 <host>`) rather than exposing it directly on public Wi-Fi.

Then in a web browser on your computer, go to the URL that `start_webapp` prints in the terminal (`http://<machine>:<port>`), as shown in the image.

![av_imitation_tmuxinator.png](../img/av_imitation_tmuxinator.png)

??? note "An alternative: start the webapp with the container shell"

    On a car or dev machine that has not been migrated to airfield, start the webapp from inside the container shell instead:

    ```bash
    cd ~/roboracer_ws
    ./container shell
    ros2 run av_imitation start_webapp
    ```

The webapp has 5 tabs: Bags, Dataset, Visualize, Analysis, and Inference. Data processing uses the first 3; the Inference tab is covered in [step 5](#5-check-the-models-output-on-the-validation-set-and-convert-to-onnx).

1. In the Bags tab, you will see a list of rosbag files that were recorded on the car.

    ![aia_bags.png](../img/aia_bags.png)

    Clicking on a rosbag file will allow you to preview the recorded data.

    Playing back the bag will allow you to view the recorded data and see what parts will be included in the dataset. The sections of the timeline marked in red are times when the L1 trigger was not depressed, and therefore will not be included in the dataset.

    You can enter any comments in the metadata texbox.

    In the Process Bag section, select the image processing options and then click "Start Processing" to extract the images and the actions from the rosbag file and save them as individual images in the dataset directory.

    > Note: `RGB`, `Gray`, and `HSV` channels are supported end-to-end by on-car `play.py` ONNX rollout; experimental `Canny` and `Depth` filters are disabled in the webapp because `play.py` does not replicate them during inference.

2. The Dataset tab will allow you to compile the extraced data into a dataset suitable for training a policy. Choose the sampling rates and duration of each example before and after the current timestep (you can use the default sampling rates). Then click "Generate Dataset" to create the dataset. This will create a metadata file which references the images and actions in the dataset directory.

    ![aia_datasets.png](../img/aia_datasets.png)

3. The Visualize tab will allow you to visualize the dataset and check for any issues. You can select a dataset and click "Visualize" to view the dataset.

    ![av_imitation_webui_3.png](../img/av_imitation_webui_3.png)

>Note: Step 2 in the image above, the training command, uses `--batch-size 32`, which needs more memory than the Jetson Orin Nano has. Run that command as shown only on the lab computer. To train on the car, use the smaller batch sizes in the next section.

### 3. Neural Network Training (Primary Workflow: Assigned UTCS GPU Lab Machine)

Run training on your assigned **UTCS GPU lab machine** (which has fast GPU memory and avoids straining the car's 8 GB Orin Nano). Open a shell in `av_imitation`:

```bash
cd ~/roboracer_ws
airfield package shell av_imitation
```

Verify CUDA is active (`python3 -c "import torch; print(torch.cuda.is_available())"` prints `True`), then test a 1-epoch smoke run:

```bash
python3 av_imitation/src/main.py --model cnn --dataset outdoor_v1 --epochs 1 --batch-size 32
```

Now launch your full training run in a 2-pane `tmux` session on your lab machine (`main.py --model cnn --batch-size 32 --epochs 1000` in pane 1, `tensorboard --logdir ~/roboracer_ws/data/experiments --port 6006 --host 0.0.0.0` in pane 2, and optionally `nvidia-smi` to monitor GPU utilization).

??? note "Fallback: training directly on the car (smaller batch size)"
    If you must train on the car's Jetson Orin Nano, plug the car into wall power, close unused processes (`jtop`), and reduce `--batch-size` to `4` (using `batch-size 32` on the Orin will trigger CUDA OOM).

Monitor the training process by watching the tensorboard logs and the output of the training script in the terminal. When training is complete, you'll see a message like this:

```bash
Epoch [30/1000] Train Loss: 0.0047 Val Loss: 0.0128
Saved best model to /home/utavXX/roboracer_ws/data/experiments/20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s/models/best_model.pth
Epoch [31/1000] Train Loss: 0.0047 Val Loss: 0.0130
Epoch [32/1000] Train Loss: 0.0047 Val Loss: 0.0129
Epoch [33/1000] Train Loss: 0.0047 Val Loss: 0.0129
Epoch [34/1000] Train Loss: 0.0047 Val Loss: 0.0129
Epoch [35/1000] Train Loss: 0.0047 Val Loss: 0.0130
Epoch [36/1000] Train Loss: 0.0047 Val Loss: 0.0130
Epoch [37/1000] Train Loss: 0.0047 Val Loss: 0.0130
Epoch [38/1000] Train Loss: 0.0047 Val Loss: 0.0130
Epoch [39/1000] Train Loss: 0.0047 Val Loss: 0.0129
Epoch [40/1000] Train Loss: 0.0046 Val Loss: 0.0128
Early stopping triggered after 40 epochs.
Training finished.
```

!!! success "Lab Notebook"
    Record the number of epochs until your model converged. Also include a screenshot of the training and validation loss curves.

### 4. Check the Training Curves

Check the training curves to ensure the model converged.

In order to understand how well the training process worked, we will first examine the training curves. If these curves look reasonable, we will then roll out the policy on the car and evaluate its performance.

With tensorboard running (Step 3), open your browser to your development computer's IP address at port 6006, e.g. [http://10.1.0.112:6006](http://10.1.0.112:6006).

The following screenshot shows three different model architectures trained on the same dataset:

![imitation_tensorboard.png](../img/imitation_tensorboard.png)

Ideally, the curves should show the training loss continuing to decrease while the validation loss plateaus or begins increasing.

!!! success "Lab Notebook — Training, Early Stopping & Validation Inference"
    1. Record your training machine hostname, exact `main.py` command, dataset sample count, and the **epoch** at which early stopping selected `best_model.pth`.
    2. Include a screenshot of your TensorBoard training and validation loss curves and explain how fast early stopping prevents overfitting.
    3. Include a screenshot from the Inference tab showing offline validation predictions (`Run Inference`) and confirm `"ONNX Available"`.

We are using [fast early stopping](https://page.mi.fu-berlin.de/prechelt/Biblio/stop_tricks1997.pdf) to prevent overfitting. So, even though you've set the number of epochs to a high value, the training will automatically stop when the validation loss stops decreasing and we'll use the model weights with the lowest validation loss.

### 5. Check the model's output on the validation set and convert to onnx

Open the model in the webapp's "5. Inference" tab, choose the same dataset that you trained the model on and the validation set, then click "Run Inference."

![imitation_convert_to_onnx.png](../img/imitation_convert_to_onnx.png)

Then, to convert the model to onnx format for inference on the car, open the model in the webapp's "5. Inference" tab, choose the same dataset that you trained the model on and the validation set, then click the "Convert to ONNX" button.

After converting to ONNX, your experiment should show the text “ONNX Available”.
![av_imitation_omnx.png](../img/av_imitation_omnx.png)

Alternatively, run the export through airfield, replacing `20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s` with the name of your experiment:

```bash
cd ~/roboracer_ws
airfield package cmd av_imitation -- ros2 run av_imitation export_onnx --experiment-name 20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s
```

> The ONNX export and the webapp's "Run Inference" tab use onnxruntime's CPU execution provider on the car — there is no GPU onnxruntime wheel for the Orin's JetPack yet. That is fine: the models are small, and the car runs the policy at the camera's frame rate. The comments in `roboracer_ws/dependencies/arm64/onnxruntime.yaml` explain why, and how to switch to a GPU build once one exists.

??? note "An alternative: export with the container shell"

    On a workspace that has not been migrated to airfield:

    ```bash
    ./container shell
    ros2 run av_imitation export_onnx --experiment-name 20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s
    ```

### 6. Rollout the policy on the car

> Note: If you trained the policy on a different machine, you will need to copy the onnx file to the car. For example, use this `rsync` command, run on the training machine, replacing `XX` with your car's ID: `rsync -avz ~/roboracer_ws/data/experiments/20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s utavXX@utavXX:roboracer_ws/data/experiments/20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s`. If this command errors out because mkdir fails, first ssh into the car and create the directory with the command: `ssh utavXX@utavXX mkdir -p roboracer_ws/data/experiments/`

The node that inferences the policy is `ros2 run av_imitation play --experiment-name <your experiment>`. It is incorporated into the `imitation_inference` plan, which also launches the recorder, the camera, joystick, vesc driver, robot description, GUI, VNC desktop, and `rviz2`. The plan reads the experiment name from the `EXPERIMENT` environment variable, so pass it on the launch line:

> Note: Replace `20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s` with the name of your experiment

```bash
cd ~/roboracer_ws
EXPERIMENT=20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s airfield project up imitation_inference
```

!!! tip "Launch from your ssh shell, not from inside tmux"
    `EXPERIMENT` is expanded by the pane's shell when the plan starts, and tmux panes inherit their environment from the running tmux server — not from the command you just typed. If you launch the plan from inside an existing tmux session, the play node may fall back to the default experiment no matter what you passed. Run `airfield project down` to tear down any previous session, then launch from a plain ssh shell. With no `EXPERIMENT` set, the plan falls back to a default experiment name.

Then, wait for the camera to load, connect the joystick, and perform an **Understand-Before-It-Acts** check: with `R1` released, point the car toward a turn vs. straight hallway and watch `ut_automata gui` to confirm predicted steering curvature responds sensibly. Then hold `R1` to let the car drive autonomously.

When you are done, tear the session down:

```bash
airfield project down
```

!!! success "Lab Notebook — Live Rollout & Failure Diagnosis (Tier 2)"
    1. Include a video of your Behavior Cloning ONNX rollout on the car.
    2. **Analytical Diagnosis:** Where did your BC policy drift or fail, and why do small per-step prediction errors compound under distribution shift ($O(\epsilon T^2)$)?

    **Researcher's Challenge (Optional):** Compare two models trained with different history lengths (`h-0s` single-frame vs. `h-1s` temporal window) or sampling rates (`5 Hz` vs. `15 Hz`) on the same track and report which generalized better.

??? note "An alternative: roll out with tmuxinator"

    The car previously launched the inference nodes from a tmuxinator configuration inside the container shell. This flow still works if airfield is unavailable, and it is the only flow available on a car that has not been migrated.

    ```bash
    cd ~/roboracer_ws/tmux/imitation_inference
    export EXPERIMENT=20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s
    tmuxinator
    ```

### 7. Extra Credit EC1 (`+2.0 pts`): Closed-Loop Improvement with DAgger

DAgger (Dataset Aggregation; Ross, Gordon, and Bagnell 2011) collects corrective human demonstrations on the exact states visited by your learned policy. Launch `imitation_inference`, hold `R1` to let the policy drive, press the red circle on your joystick to record, and whenever the car begins drifting off-course, **release `R1` and hold `L1`** to steer it back cleanly onto the track before handing control back to `R1`.

> Note: Correct the car with `L1`, not by moving the sticks while holding `R1`. The annotator only keeps segments where `L1` was held.

Process the corrective bags, merge them into your dataset, retrain your policy on your lab machine, export the updated ONNX model, and roll out the DAgger-refined policy on the same track.

!!! success "Lab Notebook — Extra Credit EC1 (`+2.0 pts`)"
    To earn EC1 credit (due `Fri 3/26`), include:
    1. Video evidence of both the **baseline BC rollout** and the **DAgger-refined rollout** on the same track.
    2. A **quantitative comparison table** reporting before-vs-after human interventions per lap, distance traveled before intervention, and lap completion rate.

## Troubleshooting

### GPU Out of Memory

If you run into a GPU out of memory error (example error shown below), try reducing the batch size.

```bash
$ python3 av_imitation/src/main.py --model mlp --dataset outdoor_v1 --epochs 1000 --batch-size 8
Starting experiment: 20251124_235734_mlp_outdoor_v1
Using device: cuda
Loading dataset metadata...
...
Output Steps: 2
...
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
Traceback (most recent call last):
  File "/home/utavXX/workspace/src/av_imitation/av_imitation/src/main.py", line 147, in <module>
    train(args)
  File "/home/utavXX/workspace/src/av_imitation/av_imitation/src/main.py", line 88, in train
    optimizer.step()
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/optimizer.py", line 487, in wrapper
    out = func(*args, **kwargs)
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/optimizer.py", line 90, in _use_grad
    ret = func(self, *args, **kwargs)
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/adam.py", line 216, in step
    has_complex = self._init_group(
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/adam.py", line 160, in _init_group
    state["exp_avg_sq"] = torch.zeros_like(
RuntimeError: NVML_SUCCESS == r INTERNAL ASSERT FAILED at "/opt/pytorch/pytorch/c10/cuda/CUDACachingAllocator.cpp":838, please report a bug to PyTorch.
```
