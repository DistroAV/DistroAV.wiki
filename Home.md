The obs-ndi plugin brings the NDI Technology into OBS. 

NDI is a Network Audio/Video Protocol allowing high quality, low latency and multi track audio local streaming.

Main Features
- **NDI Source** : receive NDI video and audio in OBS
- **NDI Output** : transmit OBS video and audio to NDI
- **NDI Filter** (a.k.a NDI Dedicated Output) : transmit a single OBS source or scene audio to NDI

***
Thank you to all the contributors of this project for their support big or small along the years.

[Donations](https://opencollective.com/distroav?utm_source=DistroAV&utm_medium=links&utm_campaign=DistroAV-Wiki)

# DistroAV Features
_This is a WIP_

## NDI Source
<img width="832" alt="DistroAV-NDI-Source" src="https://github.com/user-attachments/assets/fe8a3942-b4bf-42b5-84e6-e9971be95216" />

Options
* Source<br>
<img width="581" alt="Screenshot 2025-06-19 at 7 02 39 PM" src="https://github.com/user-attachments/assets/09df430f-4df7-4ae8-82fc-39618990d21d" /><br>
* Behavior<br>
<img width="584" alt="Screenshot 2025-06-19 at 7 02 45 PM" src="https://github.com/user-attachments/assets/1fefbc03-8bf7-4ce7-86c2-f2da5be41d7a" /><br>
* Bandwidth<br>
<img width="584" alt="Screenshot 2025-06-19 at 7 02 49 PM" src="https://github.com/user-attachments/assets/fad8e1b2-9866-42be-998f-19b32f9eaae1" /><br>
* Audio/Video Sync<br>
<img width="584" alt="Screenshot 2025-06-19 at 7 02 53 PM" src="https://github.com/user-attachments/assets/a374b784-d9c0-4a04-8a2c-d820be1aea02" /><br>
* YUV Range<br>
Set this if you know the color range for the YUV to be Limited (SDR) or Full (HDR). Choosing the wrong one will make the image look washed out.<br>
<img width="584" alt="Screenshot 2025-06-19 at 7 02 57 PM" src="https://github.com/user-attachments/assets/b2ba9643-f0d3-4149-8b6e-d3f833ec7069" /><br>
* YUV Color Space<br>
<img width="584" alt="Screenshot 2025-06-19 at 7 03 00 PM" src="https://github.com/user-attachments/assets/2fe14942-d16c-4b54-a46e-c511c4fcf1d6" /><br>

## NDI Output
(OBS Program & Preview)
<img width="240" alt="Screenshot 2025-06-19 at 7 13 35 PM" src="https://github.com/user-attachments/assets/af82eb1f-b642-475b-bab1-c4e6e9b9a67d" />

<img width="677" alt="Screenshot 2025-06-19 at 7 13 52 PM" src="https://github.com/user-attachments/assets/4ee4dd5c-ff95-4b65-a32d-2064eaacc4c2" />


## NDI Video Output Filter
(OBS Source Filter)
<img width="973" alt="Screenshot 2025-06-19 at 7 04 15 PM" src="https://github.com/user-attachments/assets/25f525dd-e837-4fa9-b898-05de534d4529" />
<img width="251" alt="Screenshot 2025-06-19 at 7 04 16 PM" src="https://github.com/user-attachments/assets/ceebe8b2-0524-4411-b810-dabb95f69456" />
<img width="973" alt="Screenshot 2025-06-19 at 7 04 30 PM" src="https://github.com/user-attachments/assets/1ce5348e-ebbc-4305-8d05-ff325e38251a" />
<img width="973" alt="Screenshot 2025-06-19 at 7 04 46 PM" src="https://github.com/user-attachments/assets/b63c4e01-eda1-40c2-a9fe-52bb31342ed3" />
<img width="973" alt="Screenshot 2025-06-19 at 7 14 32 PM" src="https://github.com/user-attachments/assets/f51d9501-33c5-46fe-8b29-a499fb1435db" />
<img width="251" alt="Screenshot 2025-06-19 at 7 14 38 PM" src="https://github.com/user-attachments/assets/60120c8f-e636-43ec-a9be-9aa4cb657f88" />
<img width="251" alt="Screenshot 2025-06-19 at 7 14 41 PM" src="https://github.com/user-attachments/assets/769ba91f-eb2c-490b-997b-5787127f530a" />

<img width="973" alt="DistroAV-NDI-Filters-Feature-Window" src="https://github.com/user-attachments/assets/6952da7a-a621-4b42-b737-857de83f5615" />

### Transparent Output / Alpha transparency

Alpha tranparency works and has been tested with the following settings:

`Colour Format: Nv12`

`Colour Space: Rec. 709`

`Colour Range: Full`

On the NDI source you must choose the latency mode: Normal (safe)

![Alpha TransparencyPNG](https://github.com/user-attachments/assets/bd72a8a2-bd1c-4993-be95-78de609cc9cc)






## NDI Audio Output
(OBS Source Filter)

<img width="973" alt="Screenshot 2025-06-19 at 7 14 32 PM" src="https://github.com/user-attachments/assets/aa0a4b11-0cb8-42aa-bcd2-d768c5a77f34" />

<img width="288" alt="Screenshot 2025-06-19 at 7 14 30 PM" src="https://github.com/user-attachments/assets/87fac569-0a66-4d01-9554-bdd6066b59a1" />

## Fix Alpha Blending filter
(OBS Source Filter)
<img width="251" alt="Screenshot 2025-06-19 at 7 14 41 PM" src="https://github.com/user-attachments/assets/4694d417-3ace-4f69-bc08-cb6353b4f30b" />
