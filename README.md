# AI_ML_football

1. Stage 1: Download the dataset and train and test the YOLO model:
   
- stage_1_train_test_YOLO_model.ipynb: Jupyter Notebook containing the code to download the dataset, train the YOLO model, and test it
  
- yolo_model.zip: contains best.pt (the YOLO 11 model after training in stage_1.ipynb)

- football-players-detection-20.zip: contains 3 folders — train, test, and validation — with images and labels for player, referee, goalkeeper, and ball. (I downloaded it from roboflow.com; see stage_1.ipynb)

- input_data.zip: Contains a video named 08fd33_4.mp4, downloaded from https://drive.google.com/file/d/1t6agoqggZKx6thamUuPAIdN_1zR9v9S_/view. This is a football game video that we will work on

- output_data_after_yolo_prediction.zip: Contains a video named 08fd33_4.mp4, which is the output of the trained YOLO model applied to the input video 08fd33_4.mp4 (from input_data.zip). See stage_1.ipynb

- track_stubs.pkl: Python pickle file to store the tracking data (Track IDs, Bounding boxes, ....)


2. Stage 2: Data Preprocessing (assigning unique IDs to each player, referee, and goalkeeper):
   
- Why we need data Preprocessing ? As you can see in the video in output_data_after_yolo_prediction (Contains a video named 08fd33_4.mp4, which is the output of the trained YOLO model applied to the input video 08fd33_4.mp4 (from input_data.zip)), the same referee or goalkeeper is detected as a player, or vice versa. In the "Image_explaining_why_data_preprocessing_is_needed_after_YOLO_+_Tracker" folder, we have example images showing a player being assigned the same ID across multiple frames — but it is not always the same player. This is an ID switch / ID mismatch problem produced by the tracker. Therefore, we need to do Data Preprocessing.

- stage_2_data_preprocessing.ipynb: Jupyter Notebook containing the code for data preprocessing

- DataFrames_after_stage_2.zip: Contains four DataFrames (CSV files), storing the tracking information for goalkeepers, players, the ball, and referees


3. Stage 3: Calculate player and ball speeds: 

- stage_3_calculate_player_and_ball_speeds.ipynb: Jupyter Notebook containing the code to calculate the speeds of players and the ball

- Stage_3_image_to_compute_homography_transformation: Folder containing an annotated image of frame 0, illustrating the homography transformation process

- DataFrames_after_stage_3.zip: Contains four DataFrames (CSV files), updated with speed information for players and the ball.


4. Stage 4: Calculate ball control:
   
- stage_4_calculate_Ball_Control.ipynb: Jupyter Notebook containing the code to calculate ball possession and determine the ball control percentage for each team


