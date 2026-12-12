1. Software requirements
Dependency	             Required version
Operating System	       Windows 10/11, 64-bit
Python	                 3.11.x (64-bit)
pip                      Latest version compatible with Python 3.11
Virtual environment	     Python venv
Package installer	       pip
Browser	Latest           Chrome, Edge, or Firefox

Important: Use Python 3.11, not Python 3.15. MediaPipe 0.10.21 and the pinned dependencies in this project are intended for the Python 3.11 environment.

2. Python package dependencies
These are the pinned versions in the updated project's requirements.txt.
Package	              Version
numpy	                1.26.4
mediapipe	            0.10.21
opencv-contrib-python	4.10.0.84
scipy	                1.13.1
fastapi	              0.115.12
uvicorn	              0.34.2
python-multipart	    0.0.20

3. Recommended pip version
Upgrade pip inside your Python 3.11 virtual environment:
python -m pip install --upgrade pip

4. After extracting the zip folder in the repo, run below commands:
   i. cd squatlab/backend
   ii. python -m venv .venv
   iii. pip install -r requirements.txt
   iv. uvicorn app:app --reload

5. Open http://127.0.0.1:8000.
