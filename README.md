# Geography-Chatbot
Comparison of RNN and LSTM models for answering geography questions using Python and PyTorch.

**Purpose**: Compare RNN and LSTM performance on reworded geography questions.

**Tools**: Python, PyTorch, Pandas, and Jupyter Notebook.

**Dataset**: Confirmed geography facts about countries, including their capitals, populations, and continents. The dataset contains 585 training questions, 73 validation questions, and 73 testing questions, representing approximately an 80%/10%/10% split. Validation and testing questions were created by randomly selecting training questions and rewording them.

**Results**: The LSTM model outperformed the RNN model by 13.70 percentage points in accuracy during the testing phase. 

**How to run**: Open the .ipynb file in Jupyter Notebook, install the required Python packages, update the dataset file path to match its location on your computer, and run the cells in order. 

**Acknowledgments**: A huge THANK YOU! to Dr. Pakhrin from the University of Houston–Downtown for their mentorship. The RNN implementation was adapted from CampusX and extended to compare RNN and LSTM models using separate training, validation, and testing datasets and checkpoint selection based on validation loss.
