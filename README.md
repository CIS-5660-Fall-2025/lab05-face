# lab06-proceduralFace

- https://www.shadertoy.com/view/WXjBWK

SURPRISE = 0:

<img width="649" height="375" alt="image" src="https://github.com/user-attachments/assets/3fa407bb-5eeb-4872-9070-30c8df37e955" />

SURPRISE = 0.5:

<img width="645" height="369" alt="image" src="https://github.com/user-attachments/assets/a1e0088a-abc4-4152-908b-83a40d513256" />\

SURPRISE = 1:

<img width="653" height="370" alt="image" src="https://github.com/user-attachments/assets/d7dd4a0d-5fae-484c-ab44-2234b1e42a7b" />


SURPRISE = 1, DREAD = 0.5:

<img width="661" height="372" alt="image" src="https://github.com/user-attachments/assets/5db191d1-e512-4024-bf13-dd0ad6153891" />

SURPRISE = 1, DREAD = 1:

<img width="642" height="366" alt="image" src="https://github.com/user-attachments/assets/09a787ba-b7af-422e-9a8e-4abcf0a75ef0" />

SURPRISE = 0.5, DREAD = 1:

<img width="654" height="373" alt="image" src="https://github.com/user-attachments/assets/bec8c866-1c4f-4490-a1d2-f3a1d2ef2a0d" />


---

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

