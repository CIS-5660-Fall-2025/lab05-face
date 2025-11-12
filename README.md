
# Saahil Gupta - lab06-proceduralFace 
- [Shadertoy Link](https://www.shadertoy.com/view/W3jBDK)
- Please note: for some reason, ShaderToy decided to play mean today and not let me make my project public or unlisted, even though my account is verified. Funny stuff. Hopefully this will be fixed by the submission deadline and I will be able to update this readme. However, in the case that it isn't, I've included the code in this PR at `main.glsl`. 

The following images show a regular face, surprised face, sleepy face, and sad face :)

<img width="1006" height="560" alt="image" src="https://github.com/user-attachments/assets/0b3c2c66-c20d-46c3-8e45-5c6e248849ce" />

<img width="992" height="558" alt="image" src="https://github.com/user-attachments/assets/ac3856a1-ee64-4aad-a19e-936ff4522609" />

<img width="1007" height="564" alt="image" src="https://github.com/user-attachments/assets/ca93fef8-b0be-4d7a-a142-3fe177039d9d" />

<img width="994" height="553" alt="image" src="https://github.com/user-attachments/assets/767f1431-ed19-4bc7-9e8b-f79c879ee4b1" />


# Instructions
Let's practice parameterization! We'll be starting with an oh-so-beautiful gingerbread man face that looks like this:
![image](https://github.com/user-attachments/assets/4707eb0a-b25e-4eda-84e3-3bb336981781)

## Setup
Start by forking [this shadertoy](https://www.shadertoy.com/view/XftyR8)

## Task 1
In the faceSDF function, add a new float parameter called SUPRISE a value between 0 and 1. Copying the way EYE_SEPARATION is used, modify the face such that the gingerbread face looks more or less surprised based on the value of SURPRISE. SURPRISE = 0 should be not very surprised, and SUPRISE = 1.0 should look very surprised. Note that the face shouldn't look broken for any value in that range!
Changing this parameter should change at least 3 geometic attributes of the face and more than one facial feature (just eyebrows are NOT SUFFICIENT).

![image](https://github.com/user-attachments/assets/76d63b1b-f3af-456a-8031-8b8da0abe125)

## Task 2
Your own parameter! Create a new attribute of your choice that maps to a procedural face characteristic in the domain of [0,1]. It SHOULD NOT be a literal attribute, eg. eye-separation or mouth size, but instead a more qualitative, subjective quality that you tie to specific geometic parameters using your design sense. Have fun!

## Extra Credit
In the faceSDF function, create a new float parameter called SADNESS. Follow the same guidelines as outlined in Task 1.
 
## Submission
- Create a pull request to this repository
- In the README, include the names of both your team members
- In the README, create a link to your shader toy solutions
- Make sure your shadertoy is set to UNLISTED or PUBLIC (so we can see them!)

