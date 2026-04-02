# VR Pointing Experiment

Describing various technical details and experiences within the VR Pointing Experiment.

* Unity tools and features
* Pupil Labs Neon XR (Unity plug-in)
* Meta Quest 3 (120hz mode) with Meta Quest Link cable
* BBTK Latency measurements
* GoPro Latency measurements
* Data collection (csv output file)

## Unity tools and features

* Unity 2022.3.62f2
* OpenXR
* XR Interaction Toolkit
* for lip sync and facial animation we use SALSA plug-in
* for eye and head gaze we use Animator.SetLookAtPosition (Mecanim feature)
* Reallusion Character Creator 4 is used for the character
* Pointing gestures are recorded in our Vicon Mocap Lab
* 3D environment is heavily modified external asset

## Pupil Labs Neon XR

- initial connection issues for real-time gaze streaming (TCP vs UDP)
- wired ethernet setup with usb ethernet adapter and 2nd network card
- no cloud connection needed, everything local
- Eye Calibration (mount, phone, in-experiment)
- eye gaze vector, hit position, object hit is saved each frame into csv file

Share example csv file here...

