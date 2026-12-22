# AI_ML_football

## 1. Stage 1: Download the dataset and train and test the YOLO model:
   
- stage_1_train_test_YOLO_model.ipynb: Jupyter Notebook containing the code to download the dataset, train the YOLO model, and test it
  
- yolo_model.zip: contains best.pt (the YOLO 11 model after training in stage_1.ipynb)

- football-players-detection-20.zip: contains 3 folders — train, test, and validation — with images and labels for player, referee, goalkeeper, and ball. (I downloaded it from roboflow.com; see stage_1.ipynb)

- input_data.zip: Contains a video named 08fd33_4.mp4, downloaded from https://drive.google.com/file/d/1t6agoqggZKx6thamUuPAIdN_1zR9v9S_/view. This is a football game video that we will work on

- output_data_after_yolo_prediction.zip: Contains a video named 08fd33_4.mp4, which is the output of the trained YOLO model applied to the input video 08fd33_4.mp4 (from input_data.zip). See stage_1.ipynb


## 2. Stage 2: Data Preprocessing (assigning unique IDs to each player, referee, and goalkeeper):

- stage_2_data_preprocessing.ipynb: Jupyter Notebook containing the code for data preprocessing

- track_stubs.pkl: Python pickle file to store the tracking data (Track IDs, Bounding boxes, ....) using YOLO and Byte Tracker

- DataFrames_after_stage_2.zip: Contains four DataFrames (CSV files), storing the tracking information for goalkeepers, players, the ball, and referees
   
----- Why Do We Need Data Preprocessing Even When Using ByteTrack? -----------
- Although we use ByteTrack to assign IDs and track objects across video frames, the tracker does not guarantee that each ID consistently corresponds to the same real-world person or player.
As shown in the video in output_data_after_yolo_prediction (containing 08fd33_4.mp4), which is the output of the trained YOLO model applied to the input video 08fd33_4.mp4 (from input_data.zip), several classification errors can occur. For example, a referee or goalkeeper may be detected as a regular player, or vice versa.
Furthermore, the folder "Image_explaining_why_data_preprocessing_is_needed_after_YOLO_+_Tracker contains" example images illustrating ID switches (ID mismatches) produced by ByteTrack. A player may be assigned the same ID across multiple frames, even though that ID does not always correspond to the same real-world player.


## 3. Stage 3: Calculate player and ball speeds: 

- stage_3_calculate_player_and_ball_speeds.ipynb: Jupyter Notebook containing the code to calculate the speeds of players and the ball

- Stage_3_image_to_compute_homography_transformation: Folder containing an annotated image of frame 0, illustrating the homography transformation process

- DataFrames_after_stage_3.zip: Contains four DataFrames (CSV files), updated with speed information for players and the ball.


## 4. Stage 4: Calculate ball control:
   
- stage_4_calculate_Ball_Control.ipynb: Jupyter Notebook containing the code to calculate ball possession and determine the ball control percentage for each team

## Final Video Results
https://github.com/user-attachments/assets/2b9a48bb-6475-450b-aa41-a2d5fb8cba86
