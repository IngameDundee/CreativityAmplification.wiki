(For an outline of the full design process used in all Case Study experiments, see the Quickstart Guide).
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
At time of experimentation, Google Assistant was not geared towards use as a writing tool (although there have been subsequent updates). The primary focus of Google Actions is as a tool for commercial use, e.g. to aid with selling goods or services in the absence of a human sales assistant. Therefore this was the key constraint around character design. As this was the first experiment undertaken, employing [Google’s Persona design walkthrough](https://designguidelines.withgoogle.com/conversation/conversation-design-process/create-a-persona.html) was used as the other main design constraint. 

### Experiment
A short Google Assistant prototype was created. Unfortunately Google do not make it possible to share work-in-progress projects made with Google Assistant. 

### Evaluation
The [design method](linktodoc) used to create Google Actions was a useful entry point for thinking about the Persona of the AI agent but was geared towards encouraging limited single-word responses from users, which made storytelling challenging.

# Case Study 2 - Spirit AI (menu-based, single character)
## Example: Restless
(For a more detailed analysis of Restless, see the toolkit Writing for AI, section 2.)

### Overview
The AI handles all characters in [Restless](https://inthewalls.itch.io/restless), but is deployed in two different ways. The player-character, a ghost, uses the AI most directly, constructing highly contextual menu options on the fly. The characterisation of a spirit struggling to communicate is used to help disguise grammatical errors and logic mismatches. The other characters’ dialogue is made up of larger pre-authored (but still context dependent) chunks, and therefore less prone to error. 

### Strengths
•	The mixture of techniques allows both freedom of player choice and coherence of narrative. 
•	Offers varied replay experiences despite a relatively short play time. 
•	Borrows effectively from the conventions of visual novels, while leveraging AI capabilities to increase complexity.
•	‘Play’ arises from exploration of available conversational options – no prescribed goals or outcomes.

### Challenges
•	UI took some trial and error to understand. Labels such as ‘Your Emotions’ and ‘Topics’ may have helped.

### Design Constraints
The [persona sheet](linktodoc) from [Case Study 1](https://github.com/IngameDundee/CreativityAmplification/wiki/AI-Powered-Case-Studies/#Case-Study-1---Google-Assistant) was used to further develop both the agent character and player character. The test piece was designed with the narrative constraints: invert the customer/assistant roles usually found in AI agents; encourage the reader-player to roleplay their character, and the game play constraint: use mood functionality.

### Experiment
A short menu-based Spirit prototype was created in which the player roleplays as a travel agent helping a difficult tourist (the AI Agent). The player is permitted to reflect their mood in their responses. However, the Time Tourist character in turn responds differently according to player behaviour, so too many rude or uncooperative responses results in the Tourist ending the conversation (further subverting the generally expected subservience of the AI agent).

Because the Spirit Character Engine Authoring Tool (CE) overwrites the Sheaf file with each save (unless a new Sheaf is created each time) an excel spreadsheet was used to capture all the Fragments created. This allowed for structural planning, and freedom to edit Fragments within the CE tool knowing that they were retained in the spreadsheet.

### Evaluation
The menu-based system allowed for quick the creation of a complex branching narrative with multiple endings. However, due to CE’s use of time as a baked-in principle, or ‘Classifier’ (e.g. Pre-defined ways of reacting to questions the user could ask which incorporate the word ‘When’), the time travel theme caused issues. The easiest way to solve this was to turn the ‘When’ classifier off, although naturally, a more robust solution (or different central topic) would be needed for a full project. 
(Please note – since completion of this toolkit, Spirit AI was shelved. However, the techniques used could be applied to another AI system, such as Charisma).
