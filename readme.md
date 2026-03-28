# 🎵 Music Generation using RNN

## 📌 Project Overview

This project demonstrates how Artificial Intelligence can be used to generate music automatically using **Recurrent Neural Networks (RNNs)**. Music is sequential in nature (notes, pitch, rhythm over time), making RNNs and LSTMs well-suited for learning patterns and generating new musical compositions.

The model is trained on MIDI files and learns relationships between:

* Pitch
* Step (time between notes)
* Duration of notes

After training, the system generates new musical sequences and converts them into a playable MIDI file.

---

## 🚀 Features

* MIDI dataset processing
* Note extraction from MIDI files
* Sequence creation for model training
* LSTM-based neural network for music generation
* Generation of new music samples
* Playback of generated music

---

## 🧠 Technologies Used

* Python
* TensorFlow / Keras
* NumPy
* Pandas
* PrettyMIDI
* FluidSynth

---


## ⚙️ Installation

Install required libraries:

```bash
pip install pretty_midi
pip install tensorflow
pip install pandas numpy
sudo apt install fluidsynth
pip install pyfluidsynth
```

---

## ▶️ How It Works

### 1. Load MIDI Dataset

The dataset contains `.mid` files used for training the model.

### 2. Extract Notes

Each MIDI file is converted into structured note data:

* Pitch
* Step
* Duration

### 3. Create Sequences

Sequences of notes are created so the model can learn patterns in music.

### 4. Train the Model

An LSTM neural network is trained to predict the next note in a sequence.

### 5. Generate Music

After training, the model generates new musical notes which are converted into a MIDI file.

---

## 🧩 Model Architecture

* Input Layer
* LSTM Layer
* Dense Layers:

  * Pitch Prediction
  * Step Prediction
  * Duration Prediction

---

## 📊 Output

The trained model generates new musical compositions stored as:

```
generated_music.mid
```

You can play this file using any MIDI player.

---

## 📈 Future Improvements

* Use larger datasets
* Add multiple instruments
* Improve melody quality
* Deploy as a web app
* Real-time music generation

---
