# Quads
Minecraft models use groups of quads (faces) to determine the model part
 
Each model part consists of a few quads (faces). HMI allows you to move those indididual quads.

Quads of the model have an ID starting from 0 to the last quad of the model

We should use those quad IDs to understand which ones we need to move

### How do i find which quads to move?
Here we have the example axolotl model i will use

<img width="528" height="617" alt="изображение" src="https://github.com/user-attachments/assets/20afce7d-2ce3-4137-b74c-8a6d491e4b3f" />

Looking at the blockbench model structure we can see the individual model part names. In this example we can see "head" part selected

<img width="1191" height="617" alt="изображение" src="https://github.com/user-attachments/assets/fdb5b272-746c-441a-ba11-36c4796e124a" />

Okay, we now understood that we want to move the head of the axolotl, so we must now open a model .json in any text editor and look specifically at the `elements` field

<img width="695" height="599" alt="изображение" src="https://github.com/user-attachments/assets/5df1d8a8-1503-46e1-ae92-f1416367740c" />

Now we should count how much faces are inside that model part

<img width="695" height="599" alt="изображение" src="https://github.com/user-attachments/assets/86435855-b289-435e-87d1-3feedb1e4fef" />

We have 6 faces in that model part, so if we we need to move that exact model part we have to move quads from 0 to 5.

Code example
```lua
animator:moveY(0, 5, 1) -- moves quads with ID 0, 1, 2, 3, 4 and 5 on the Y axis by 1
``` 