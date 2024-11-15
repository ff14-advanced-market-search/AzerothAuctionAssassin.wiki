# How to fix CPU or Memory issues 

If your PC is slowing down while running AAA then you should change the `Number of Threads` in the `Application Settings` menu.  Lower threads will have less of an impact on CPU while higher threads may give a bit of faster scanning.

The default is 48 threads, but you should make this lower like 10 if your CPU is maxing out and slowing down your computor.

<img width="726" alt="Screenshot 2024-11-15 at 10 04 21 AM" src="https://github.com/user-attachments/assets/afd1c51a-874d-4455-88e4-560bab494123">

## What does `Number of Threads` mean?

Number of threads limits how many requests AAA makes to blizzard at the same time concurrently. AKA how many realms AAA will search in the same exact second.  You should never make more threads then the number on your CPU. 

- There are under 100 realms in both EU and US realms so setting this to 99 will search all realms at once. 
- It takes less than one second to search the data on any realm so even if you make it very low at 10 threads the difference may only be getting messages over the period of 20 seconds instead of 15 seconds for all realms. 

[Watch this to find out how many cores you have on your PC](https://www.youtube.com/watch?v=xKTdiO2X5Dk)

Example on my mac with 32 cores:

<img width="275" alt="image" src="https://github.com/user-attachments/assets/6f081ac4-3ae1-4830-9b4b-638d78fd6118">

## What happens when you use a `Number of Threads` higher than your core number?

If I have 32 cores and set 99 threads then it can only do 32 things at once.  How can it do 99? Well it will slow down and share the cpu by switching between tasks. Essentially it will start to split up its time and give each thread 1/3 of a second and then stop to let another one have it. 

[Watch this for more info.](https://youtu.be/mK9jP8p9c-E?t=97)

## How to speed up scans if you have a really good CPU

Then fuck it and do 99 threads, RIP your CPU and Memory but it might be a few seconds faster than the rest and we are all about speed here so yolo it until your PC burns down.