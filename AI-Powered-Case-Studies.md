(For an outline of the full design process used in all Case Study experiments, see the [Quickstart Guide](https://github.com/IngameDundee/CreativityAmplification/wiki/Quickstart-Guide)). PDF version available [here](https://github.com/IngameDundee/CreativityAmplification/blob/main/Toolkits/Quickstart%20Guide.pdf).
(Please note – since completion of this toolkit, Spirit AI's Character Engine has been retired. However, the techniques used could be applied to another AI system, such as [Charisma](https://charisma.ai/), and its underlying engine, [Expressionist](https://github.com/james-owen-ryan/expressionist), remains available).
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
A short Google Assistant prototype was created. Unfortunately Google do not make it possible to share work-in-progress projects made with Google Assistant, although the planning documents can be found [here](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/AI/Time_Tourist/Google_Assistant). 

### Evaluation
The design method used to create Google Actions was a useful entry point for thinking about the Persona of the AI agent but was geared towards encouraging limited single-word responses from users, which made storytelling challenging.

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
The [persona sheet](https://github.com/IngameDundee/CreativityAmplification/blob/main/Projects/AI/Time_Tourist/Google_Assistant/Time%20Tourist%20Persona%20Design.pdf) from [Case Study 1](https://github.com/IngameDundee/CreativityAmplification/wiki/AI-Powered-Case-Studies/#Case-Study-1---Google-Assistant) was used to further develop both the agent character and player character. The test piece was designed with the narrative constraints: invert the customer/assistant roles usually found in AI agents; encourage the reader-player to roleplay their character, and the game play constraint: use mood functionality.

### Experiment
A short menu-based [Spirit](https://web.archive.org/web/20210115183354/https:/www.spiritai.com/character-engine/) prototype was created in which the player roleplays as a travel agent helping a difficult tourist (the AI Agent). The player is permitted to reflect their mood in their responses. However, the Time Tourist character in turn responds differently according to player behaviour, so too many rude or uncooperative responses results in the Tourist ending the conversation (further subverting the generally expected subservience of the AI agent).

Because the Spirit Character Engine Authoring Tool (CE) overwrites the Sheaf file with each save (unless a new Sheaf is created each time) an [excel spreadsheet](https://github.com/IngameDundee/CreativityAmplification/blob/main/Projects/AI/Time_Tourist/Spirit_AI/Script_Draft_2xlsx%20.xlsx) was used to capture all the Fragments created. This allowed for structural planning, and freedom to edit Fragments within the CE tool knowing that they were retained in the spreadsheet.

### Evaluation
The menu-based system allowed for quick the creation of a complex branching narrative with multiple endings. However, due to CE’s use of time as a baked-in principle, or ‘Classifier’ (e.g. Pre-defined ways of reacting to questions the user could ask which incorporate the word ‘When’), the time travel theme caused issues. The easiest way to solve this was to turn the ‘When’ classifier off, although naturally, a more robust solution (or different central topic) would be needed for a full project. 


# Case Study 3 – Spirit AI (free text input, single character)

## Example: Galatea 
### Overview
Now more than 20 years old, [Galatea](https://ifdb.org/viewgame?id=urxrv27t7qtu52lb) is an example of a non-AI free input conversational game.

The player takes on the role of an art critic tasked with interviewing a sentient statue, Galatea. Galatea remembers what has previously been said and her mood and responses change accordingly.

Galatea’s responses are all pre-authored, but the player will only see a tiny fraction of them in any one playthrough.

### Strengths

•	A huge amount of player freedom and experimentation to discuss whatever topics they choose (to a point)

•	Essentially a text adventure reframed as a conversation

•	Great replay value

•	Galatea has a strong personality

### Challenges

•	Very code and text heavy – a huge amount of work for the creator, some of which can now be alleviated with AI-powered tools (e.g. mood tracking)

### Design Constraints
The main gameplay constraint was to allow the player free text input. The main narrative constraint was to reuse the characters and story from the previous experiment, but further explore mood functionality.
Experiment
Much of the dialogue from the previous experiment was carried over, with additional mood text and controls added to make the Time Tourist’s behaviour more consistent. 

Again, use of an Excel spreadsheet for story fragments made tracking them easier. Traits and the responses required to set or clear them were also added to the excel.

### Evaluation
Compared to the menu-based responses, a great deal more text was required to ensure the AI’s responses were both flexible and appropriate to the user’s input. This version contained approximately 2600 words compared to around 1080 words in the previous dynamic menus test.

Writing for free text was more difficult, as the narrative was not as clearly defined, and allowed more free-form narrative exploration. However, this was where having a character persona in place proved useful, as it suggested potential avenues of conversation. In a fully-fledged project, more time should be assigned to considering suitable conversation topics and finding ways of bringing them to the player’s attention in a manner that seems natural. 

As with other elements, more detailed planning is required to use the moods feature with a greater degree of complexity, as it is more difficult to ensure Traits are triggered or removed in Free Text mode than when using Dynamic Menus, because the player is not limited to a group of choices. 

# Case Study 4 – AI-collaborative development (free text input, multiple character)

## Example: Sunspring
(For more detailed information on Sunspring see Writing With AI section 2) 

### Overview
Three characters living in a future where people sell their blood have an argument over their relationship.

An AI trained on science fiction scripts was given a prompt to write its own. This was then edited and [filmed](https://www.youtube.com/watch?v=LY7x2Ihqjmc). 

### Strengths

•	Gives insight into the structure and key features of science fiction scripts in an innovative, unusual way

•	Using the science fiction genre makes some of the more bizarre plot points more acceptable to the audience

•	The original [AI-authored script](https://www.docdroid.net/lCZ2fPA/sunspring-final-pdf) is also available, indicating the editing choices which were made.

### Challenges

•	Still essentially word salad throughout – the writers’ interpretations and actors’ performances are what make the film intriguing rather than the text itself.

### Design Constraints
(Constraints are described in more detail in the design document) The process must result in a multi-character free input game. The creator must collaborate with an AI in some way. The characters and the central ideas of the plot must be chosen by the AI. However, due to the lack of coherence in Sunspring it was decided the text would be human-authored.

### Experiment
The initial phase involved brainstorming with the AI chatbot [Mitsuku](https://www.pandorabots.com/mitsuku/) to develop a game concept. This was then recorded in a [design document](https://github.com/IngameDundee/CreativityAmplification/blob/main/Projects/AI/Elevenses_with_Eddie_Murphy/Spirit_AI/MultiCharacter_Script_Draft.xlsx).

### Evaluation
Brainstorming proved extremely difficult in some instances, since the bot was clearly designed to give non-committal responses. Paul Piwek provides some suggestions for approaching conversations with dialogue systems as ‘dialogue games’ in order to understand how they work and test their limits. While not always successful, developing and employing these strategies proved useful in a variety of ways. 

***

>“Each dialogue participant needs a dialogue strategy.”

Paul Piwek (2017) ‘Dialogue with Computers: Dialogue games in action’. In J Mildorf & B Thomas (eds). Dialogue Across Media. John Benjamins: Amsterdam & Philadelphia. p. 184.

***

Attempting to extract ideas from the bot became a creative act in itself, and there were moments where it volunteered information, usually incongruously, which led to a very surreal narrative design. While this method of collaboration would likely only be useful for highly experimental works, the process of seeking solutions from an AI meant there were no moments of creative block or uncertainty – suggestions were always available. Therefore, if a more tailored AI partner or generative tool was developed, this could be highly beneficial to the writing process. 
 
# Case Study 5 – Charisma AI (free text input, multiple character)

## Example: Catfish
### Overview
[A multi-character AI story made with Charisma AI](https://catfish.pilots.bbcconnectedstudio.co.uk/) in which the player takes on the role a dating app user who is catfished by a dog.

The characters interact with one another and the player, remembering key information such as the player’s name and keyword comments. 

### Strengths

•	Framing narrative of a dating app well-suited to the format of the dialogue content

•	Characters respond to one another and the player quickly but it’s possible to interrupt them, allowing different types of conversation to occur

•	Charisma allows for the use of images which permits other forms of interaction and communication

### Challenges

•	The majority of the conversation between the characters seems highly scripted – the player’s input only really affects one on one conversations

### Design Constraints
Building on previous experiments, AI characters should interrupt the player and each other, sometimes talking amongst themselves and excluding the player.

Key Charisma features such as key word recognition, story **[gating](https://github.com/IngameDundee/CreativityAmplification/wiki/Glossary#gating)** and character mood should be tested. 

### Experiment
The co-design document from the previous case study was used to create an outline script ready for implementation into the chosen engine. 

### Evaluation
Planning for multiple characters in excel was extremely difficult, particularly when attempting to gate information according to which player interactions had occurred with which characters. Using a branching authoring system, such as Twine, might be better for planning future complex multi-character works of this kind.

Initially, the plan was to implement the text into Spirit AI’s Character Engine. However, unfortunately there were initially some compatibility issues between Spirit and the latest Mac OS, and eventually Spirit was mothballed, forcing a  switch to Charisma. While Charisma lacks the Spirit’s Fragment system (and therefore the same degree of randomisation and replayability), its authoring system is much more visual and therefore closer to Twine. 

This provided a good opportunity for testing the benefits of a visual representation of AI-powered narrative. It was generally far easier to follow narrative pathways, and identify gaps where more responses might be needed although the knowledge model was a little harder to keep track of as it was split across more locations than in Spirit’s single entities database. 

Due to Charisma’s own sharing platform, it was possible to share both the [test project](https://charisma.ai/play/806) and a later app version of Euphonia.

# Case Study 6 – Spirit AI, Microsoft Azure, Unity (free text input, single character, integrated systems) 

## Example: Escape Plan
### Overview:   
Another demo from Spirit AI’s development kit, Escape Plan shows Spirit AI working in conjunction with 3rd party voice and animation.

The player is able to converse with the character, Kara, by typing responses and having her reply verbally in real time. 

### Strengths

•	Despite the fact that Spirit is essentially stitching together syllables on the fly, Kara’s speech flows smoothly

•	Spirit consults and utilises mood data with no appreciable dip in conversation speed

•	There’s a clear difference in the tone of responses when Kara’s mood is set to ‘rude’ compared to ‘friendly’

•	The various elements appear well-integrated

### Challenges 
•	Dialogue is still largely scripted – there doesn’t appear to be much use of the fragment system in what is shown

•	When the player repeatedly calls Kara ‘sexy’ the AI only appears to notice in the first instance, and subsequent repetitions don’t seem to affect responses or moods

### Design Constraints
The character and narrative should exemplify ideas of ‘unnaturalness’ and ‘inversion of natural order’. The game should allow testing of integration of key functionality including: text-to-speech (TTS) and speech-to-text (STT), 3D modelling & animation, spatial audio and sound effects and use of moods and fragments in concert with these elements (see the design document for more details).

### Experiment 
A short demo was made in which the player is able to speak to the AI character Euphonia and have her respond both vocally and via text on screen. With the termination of Spirit CE, a Charisma app version which substantially expanded and restructured the narrative, was subsequently created.

### Evaluation
It was originally intended that this would be a VR experience, but this element of production was shelved due to COVID. However, all other elements were successfully incorporated and integrated, with some caveats.

The STT functionality was very sensitive to background noise, and therefore a ‘speak’ button had to be employed to limit the time the system is ‘listening’. Similarly, the STT struggled to interpret certain accents and voices – permitting users to type their responses is recommended for future iterations to aid accessibility. For a full analysis of the creation process, see Lynda Clark, Jung In Jung, Stuart Anderson, Paul Blackham, & Divij Sood (2020) [‘Euphonia: Reflecting on the Design of an AI-Powered Voice-Controlled Narrative Game.](https://dl.acm.org/doi/10.1145/3383668.3419913) CHI PLAY EA '20. New York: Association for Computing Machinery (ACM). Preprint version available in the Github Repository. 

For all supporting documentation and files relating to all case studies listed here, see the [Github Repository](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/AI).
