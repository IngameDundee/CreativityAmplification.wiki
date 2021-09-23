# Case Study 1 - Google Assistant
## Example: Sherlock Holmes Mysteries
### Overview
[Sherlock Holmes Mysteries (SHM)](https://www.youtube.com/watch?v=rYqVSAPWIQE) is a ‘voiced story driven investigation game’ for mobile and smart devices using Google Assistant. Google Assistant acts as a platform to deliver the game, meaning the AI itself does not play a role or character in the story, but the player may speak, type or select ‘chip’ responses. [SHM is based on the board game Sherlock Holmes Consulting Detective](https://boardgamegeek.com/thread/2086025/sherlock-mysteries-shcd-inspired-game-google-assis), in particular the user-created investigation Case of the Clay Pots.

The player may access a map, an inventory of clues and a newspaper. The map and clue inventory are dynamically updated as the player progresses, the newspaper is for reference only. Most locations feature an image and audio clip which describes the scene, although it is possible to view transcripts of these in the investigation log.

### Strengths
•	Gameplay is non-linear and exploratory retaining the feel of the source material.
•	Use of Google Assistant as a platform rather than an integrated component makes for accessible play with various control options available.

### Challenges
•	Hints are often given repeatedly, even after the related clue has already been obtained. This is in part inherited from the source material, but is magnified in a digital game with very broad objectives (e.g. find the killer, motives etc) and makes it difficult to maintain a sense of progress in spatial, gameplay and narrative terms. A more detailed investigation log could help with this. 
•	There’s little in the way of introduction and those who are not adept Google Assistant users may struggle to even find help and hints. An initial tutorial scene, or help page with full command list could prove useful for beginner players.

### Design Constraints
At time of experimentation, Google Assistant was not geared towards use as a writing tool (although there have been subsequent updates). The primary focus of Google Actions is as a tool for commercial use, e.g. to aid with selling goods or services in the absence of a human sales assistant. Therefore this was the key constraint around character design. As this was the first experiment undertaken, employing [Google’s Persona design walkthrough](https://designguidelines.withgoogle.com/conversation/conversation-design-process/create-a-persona.html) was used as the other main design constraint. (For an outline of the full design process, see the Quickstart Guide).

### Experiment
A short Google Assistant prototype was created. Unfortunately Google do not make it possible to share work-in-progress projects made with Google Assistant. 

### Evaluation
The [design method](linktodoc) used to create Google Actions was a useful entry point for thinking about the Persona of the AI agent but was geared towards encouraging limited single-word responses from users, which made storytelling challenging.