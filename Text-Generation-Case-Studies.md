(For an outline of the full design process used in all Case Study experiments, see the [Quickstart Guide](https://github.com/IngameDundee/CreativityAmplification/wiki/Quickstart-Guide)). PDF version available [here](https://github.com/IngameDundee/CreativityAmplification/blob/main/Toolkits/Quickstart%20Guide.pdf).
There is a PDF version of this document [here](https://github.com/IngameDundee/CreativityAmplification/blob/main/Case_Studies/Text%20Gen%20Case%20Studies.pdf).

# Case Study 1: Trice (Twine Sugarcube)

## Example: The Zoo of Unnamed Creatures
### Overview
A short demo illustrating potential usage of [Trice](https://github.com/incobalt/Trice/blob/master/README.md). (For a brief overview of the demo’s content, see the [Writing with Text Generators Toolkit](https://github.com/IngameDundee/CreativityAmplification/wiki/Writing-with-Text-Generators#214-zoo-of-unnamed-creatures). For more information on Grammars in general and Tracery in particular, see [this section](https://github.com/IngameDundee/CreativityAmplification/wiki/Writing-with-Text-Generators#23-potential-tools-and-methods) of the toolkit).

### Strengths
•	Easy to generate large volumes of text with just a few **[grammars](https://github.com/IngameDundee/CreativityAmplification/wiki/Glossary#grammar-text-generation)**

•	Nesting grammars (placing one inside another) allows for even greater variation

•	Automatically handles grammar rules such as plurals, capitalisation etc

•	Having Tracery within Twine makes it easier to integrate text generation into other kinds of narrative

### Challenges
•	Only available for Twine Sugarcube rather than the more beginner-friendly Harlowe. 

•	Storing generated results to variables can prone to being accidentally overwritten due to the looping nature of the tool.

•	Obviously this is only a demo piece, but the story is very simple: adding complexity dramatically increases the difficulty of using the tool with minimal code

### Design Constraints
The initial aim was to create a generator using only Trice’s main features: Grammars and Rules, and Twine’s main feature, branching. A second experiment was added to explore the use of variables and attempt to create a narrative frame to the generated content.

### Experiments
A [Creative Prompt Generator](https://notagoth.itch.io/creative-prompt-generator) was created followed by a [Eurovision Song Contest Generator](https://notagoth.itch.io/eurovision-song-contest-commentary-generator). 

### Evaluation
As observed in the demo piece, Trice allows rapid generation of large volumes of text. Grammars are easy to expand, with little to no risk of breaking systems elsewhere, even when one grammar is re-used in multiple places. The key issue with the Creative Prompt Generator was that attempting to bring the disparate generated results together in one grammar resulted in tense inconsistencies and incoherent textual mash-ups. However, this could be addressed either by adjusting the JSON code used in Tricery to create new rules, using Twine variables (e.g. setting a variable to maintain coherence) or simply by taking more care in the structuring of the fragments (e.g. ensuring the same tense is already used throughout).

The Eurovision Song Contest Generator was an attempt to add a framing narrative around the generated text. This was done via a narrator voice which maintained consistent tone even where the text itself varied. Download the index.html file [here](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/Creative_Prompt_Generator/Twine_Sugarcube), and/or [clone the repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) and open it in Twine to examine this concept further. Please note you will also need the Tracery files contained in the same folder in order to run the generator locally - this should work automatically from the cloned repository but you will need to copy the whole folder if moving them around elsewhere. 

# Case Study 2: Bitsy

## Example: Subject and Subjectivity
### Overview
While not made with Bitsy, [Subject and Subjectivity](https://tineola.itch.io/subject-and-subjectivity) is one of the few examples found containing the desired functionality: simple, varied dialogue with limited gameplay. 

The player joins a tea party with three debutants who discuss a variety of potential suitors at random. The player can change the conversational topic, or the speaker, by clicking environmental elements.

### Strengths

•	Characters respond to context of conversation

•	Different settings allow for varying levels of gameplay & randomisation
 
•	Characters can continue with or without player input

### Challenges

•	Complexity, speed and randomness of conversation can make it difficult to know when (and if) to intervene)

•	Abstract nature of interface means controls aren’t intuitive (although instructions are provided prior to beginning)

•	Characters lack distinctive ‘voice’ (presumably because they are sharing some grammars)

### Design Constraints
The complexity of Subject and Subjectivity could not be recreated in Bitsy without additional code. However, the key elements drawn on were the creation of a world where narrative exploration is the key mode of interaction, there’s no win state (the experience ends when the player has had enough), experimentation with degrees of randomisation and use of Bitsy’s dialogue shuffle feature.

### Experiment
[Bake Off Eternal](https://notagoth.itch.io/bake-off-eternal), a short Bitsy narrative with generated elements was created. You can view the html file [here](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/BakeOff_Eternal/Bitsy) [clone the repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) and open the file in Bitsy to examine the generator further.

### Evaluation
Bitsy’s simple colour palettes mean that games created with the tool typically display a kind of **[visual rhetoric](https://github.com/IngameDundee/CreativityAmplification/wiki/Glossary#visual-rhetoric)**, with players naturally encouraged to attempt to interact with items which stand out from the rest of the environment, and/or have animations applied to them. 

The techniques learned while creating grammars with Tracery (e.g. **[‘nesting’](https://github.com/IngameDundee/CreativityAmplification/wiki/Glossary#nesting-text-generation)**) were useful here, since the ‘shuffle’ function works in much the same way as a grammar. Similarly, this piece built on the techniques of the Eurovision Song Contest Generator, using the expectations and conventions within an existing IP to aid with a framing device for the randomised content. While obviously this would not be possible in a commercial game, grounding the randomised content within a familiar framework (as in Subject and Subjectivity’s use of the debutant ball) may help readers better make sense of otherwise inconsequential dialogue. 
 
# Case Study 3: Twine (Harlowe Storylets)

## Example: The Master of the Land
### Overview
A woman with an anxiety disorder must navigate social, cultural and physical landscapes. 

Time moves on around the player-character, Irene, and this causes changes to the location and behaviour of other characters, the weather, the party’s events etc. For a full analysis of [The Master of the Land](https://pseudavid.itch.io/the-master-of-the-land), see the [Writing With Text Generators Toolkit](https://github.com/IngameDundee/CreativityAmplification/wiki/Writing-with-Text-Generators#212-the-master-of-the-land).

### Strengths
•	Feels like a living world

•	Highly replayable – it’s impossible to see everything in a single playthrough

•	The movement of time gives a sense of urgency to your actions

### Challenges
•	The rapid movement of time and characters can also feel frustrating at times – it’s entirely possible to miss important events

•	Because the characters move around a lot and the player-character already knows them, it can be difficult to make sense of the relationships between characters and/or develop those relationships

### Design Constraints
The system must result in a living eco system of some kind, with a light narrative and some persistent story elements. The main features of [Twine’s Storylet system](https://videlais.com/2021/01/22/working-with-storylets-in-harlowe-3-2-and-later/): opening and closing storylets, setting urgency and exclusivity.

### Experiment
There was some initial brainstorming on a Google jam board, although very little of this made it through to the final work [(Woodland Wanderings)](https://notagoth.itch.io/woodland-wanderings) beyond the overall concept – a text-based narrative taking the reader-player on a walk through a woodland that changes with the seasons. 

### Evaluation
The storylet system was unfortunately somewhat unintuitive to use, and limited by the fact that Twine converts passage names into links to show storylet content to the user, which telegraphs to the reader-player when they are returning to the same passages, even if other methods are being used to vary content within the passages themselves (such as the ‘either’ command). Because the passage names are called from an array, the way they display is also somewhat limited. A workaround is possible to rename passages on the fly, but this is a little convoluted (see the section named ‘Storylets_Seasons’ either in the Twine html file, or in the code in the PDF.) It was also necessary to find workarounds to vary the links shown when more than one link is available (default behaviour seems to be to always show the same two links – you can see the workarounds in the passages named Spring, Summer, Autumn and Winter). However, it is worth noting that this was the first piece created with a storylet system, and therefore some of the issues may have been simply due to a lack of familiarity. You can view the html file [here](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/Woodland_Wanderings/Twine_Harlowe/Woodland_Wanderings). [Clone the repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) and open the file in Twine to analyse it further.

# Case Study 4: Twine Harlowe (Generation & Narrative 1)

## Example: Mainframe
### Overview
In [Mainframe](http://mainframe.intelligent-artifice.com/), you are the only surviving crew member on a spaceship that has suffered a catastrophic failure of some kind. You must search the ship and attempt to reboot the mainframe.

This work makes use of specialist [corpora](https://github.com/IngameDundee/CreativityAmplification/wiki/Glossary#corpora) to randomise the text. The narrative is very light, and much of it is implied rather than explicitly explained to allow for the generated text. 

### Strengths
•	No replay is quite the same due to the vastness of the corpora used 

•	Grammars and corpora used all match the tone of the piece, meaning it’s highly atmospheric

•	Lack of specificity around core story serves dual purpose of avoiding contradicting generated text and developing a sense of mystery

### Challenges
•	Goals, progress and end point are unclear due to randomisation and mysterious tone. Some actions change the environment and player character, but the impact of this is not communicated to the player

•	Structures become repetitive very quickly. While the text itself is incredibly variable, the basic loop of gameplay is very short (explore, find, return to mainframe). This would not be a problem were it not for the challenge above.

### Design Constraints
Building on the learnings from the previous Tracery and storylets experiments, recreate the function of Tracery in Twine Harlowe, rather than the more code-heavy Twine Sugarcube. 

Keep narrative light, with the focus being on using grammars in a complex manner to keep the narrative varied, but also make the impact of the reader-player’s choices clear. 

### Experiment
A [short fantasy story generator](https://notagoth.itch.io/short-fantasy-story-generator?secret=fCPRYEAlYoJGGIl4xVpld8BYwvg) was created. ( Files available (here)[https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/Fantasy_Short] ). While the story and central characters change each time, the overall structure is very simple and remains the same – the reader-player may choose between joining the family business and striking out alone, a disaster of some kind befalls the player character and then, dependent on previous choices, they may return home, continue their new life, or travel elsewhere. Depending on player choices, they may also meet a spouse. The final section acts as a summary which reports the player’s actions back to them. 

### Evaluation
It is possible to recreate much of Tricery/Sugarcube’s functionality in Harlowe simply by using datamaps and the ‘display’ function. However, the finally summary section needed a lot of conditional text to ensure it worked in all eventualities. 

# Case Study 5 – Twine Harlowe (Generation & Narrative 2)

## Example: Persona 5
### Overview
A teenager must keep up the pretence of school and social life while acting as a vigilante superhero.

The narrative is **[modular](https://github.com/IngameDundee/CreativityAmplification/wiki/Glossary#modular-stories)** (another form of storylet-based storytelling), with the reader-player able to pursue friendships with characters, each with their own individual storylines, alongside the main plot. For more on the narrative design of the Persona games, see [this article](https://journals.sagepub.com/doi/pdf/10.1177/1555412011402675) by Todd Harper.

### Strengths
•	Creates a sense of a living world as characters move between locations and send text messages

•	Movement of time creates a sense of urgency and a need for time management

•	Linear sections between generated and/or player-selected sections make relationships between characters clear and appealing

### Challenges
•	Possible to miss events due to lack of time management or understanding of characters’ movement schedule

•	Limited randomisation reduces sense of a living world in subsequent playthroughs

### Design Constraints
The aim was to create something where randomisation supported the narrative without directing it entirely. It was decided there should be player choice, but narrative should be central. The techniques of randomisation and generation used should exemplify the themes of the plot.

### Experiment
The [story](https://notagoth.itch.io/uncle) and generated functions were fully plotted via a [Google Jam board](https://jamboard.google.com/d/1Xg5gDh8ovwD_2Lwg_JfMLbaEAc29jkXQk-13GYkmTWY/edit?usp=sharing) (PDF version). The work was made in Twine with a mixture of randomly generated phrases, branching choices and conditional storylets within a linear narrative frame. The techniques used represented the random, surprising and changeable nature of grief, with different generative methods serving different purposes. View the project files [here](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/Uncle).

### Evaluation
This work used different types of generation for different purposes to simulate grief, both from the perspective of someone grieving and someone attempting to support the bereaved. For example, the Uncle’s behaviours (the passage called "activity" in the code) cover a range of potential expressions of grief, from mindlessly trying to pass time, to organisational tasks associated with a loved one’s death, to trying to find reminders of the deceased. Using ‘display’ rather than ‘shuffle’ or a variable means they can be reused, and that the system does not record which actions have already been displayed. This means the Uncle may repeat behaviours, behave logically one day and strangely the next, and vice versa. The TV programmes and radio shows the player may choose to encounter are similarly randomised to create a sense of a world continuing around them, which may at times seem nonsensical. When combined with choices (and the withholding of choices) these methods help the reader to experience the bizarre and unsettling nature of supporting someone who is grieving. For a deeper analysis of these ideas, see the academic paper [All the Small Things: Depicting the Randomisation of Grief in Digital Fiction](https://github.com/IngameDundee/CreativityAmplification/blob/main/Academic_Papers(Pre-Print_Drafts)/Depicting_the_Randomisation_of_Grief_in_Digital_Short_Fiction.pdf). 

# Case Study 6 – Ink (Generation Only)

## Example: Poem Generator
### Overview
Using a pre-defined framework, the user may choose keywords to [generate a poem](https://www.poem-generator.org.uk/love/), or use random generation. 

### Strengths
•	Very quick and easy to use

•	No poetic ability is required

•	Variety of generators can produce different types of poems

### Challenges
•	The framework of the love poem in particular means that the poems become very repetitive very quickly

•	Often the descriptions are so random they make very little sense

### Design Constraints
The central constraint here was to test the affordances of Ink as a generator. However, based on the learning from the poem generator and previous experiments, it was decided that a non-rhyming, abstract poetic form would give the greatest freedom for creating interesting content. As with all the generators created, it needed to be easily expandable.

### Experiment
A very [short poetry generator](https://notagoth.itch.io/weird-poetry-generator) was created that used Ink’s shuffle feature alongside nesting and diverts (having some random options divert to particular endings or other randomised sequences). 

### Evaluation
I personally found Ink to be more straightforward for generation than Twine’s storylet system, as it allows a greater amount of authorial control (although accept that this may be off-putting for new users). 

As I’m not a poet and have minimal knowledge of poetry, sticking to one kind of very short, minimalist poetry with no set rhyme scheme seemed like the most sensible approach. While I would never argue that the poems generated could be considered ‘good’ by any normal critical metric, I would suggest that they offer more variety of form and invite interpretation more readily from the reader than the poems from the [example generator](https://github.com/IngameDundee/CreativityAmplification/wiki/Text-Generation-Case-Studies#overview-4). 

The main issue here was that in allowing the poems greater variation and ambiguity, many veered away from love and potentially towards horror, as in the example given below! View the ink file [here](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/Weird_Randomised_Love_Poem/Ink). [Clone the repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) and open the file in Inky to better understand the example.

***

>I stand.  
>Blood freezes beneath my fingernails.  
>My fear is a beating drum and you are its door.   

Poem generated with A Weird Randomised Love (?) Poem, Clark (2021)

***

# Case Study 7 – Ink (Generation with Narrative)

## Example: Watch_Dogs Legion
### Overview:   
The player commands a team of hackers who undertake covert operations.

[Every character in the game is procedurally generated](https://www.youtube.com/watch?v=SXn_c-HM0Vk), and many can be recruited. They have friends and likes and dislikes which are updated dynamically according to player actions (for example, if a character is largely virtuous and they witness the player character committing a crime, their opinion of the player character will decline).

### Strengths
•	While many character traits (of both personality and appearance) are randomised, this is within a strict rule set to prevent any completely outlandish match ups (for example, a punk who works at the Bank of England)

•	Replaying will always have the same basic storyline, but might have a different feel due to the team recruited and their individual traits

•	Varied voices and ways of speaking helps create realistic characters

### Challenges 
•	Procedurally generated missions become quite repetitive quite quickly

•	An enormous amount of work (both writing and systems design) has gone into this narrative, which is completely out of reach for most creators 

### Design Constraints
Building on lessons learned from both Woodland Wanderings and Uncle, the basic concept of Woodland Wanderings should be rebuilt in Ink. However, the work should contain more story, with a sense of continuity between locations and seasons. Generation should be a mixture of procedural and randomisation.

### Experiment 
The ink version of Woodland Wanderings, [Getting Back Out There](https://notagoth.itch.io/getting-back-out-there), uses the same basic framework, but animals are introduced which the player may see repeatedly. Choices are also consistent (the player can visit the same location each time) although the locations still change with the seasons and some elements are randomised.

Due to the complexity of the system being created, [Excel was used for the initial planning document](https://github.com/IngameDundee/CreativityAmplification/tree/main/Projects/Text_Gen/Getting_Back_Out_There), in order to create an ecosystem of animals and environments, plus some additional narrative moments. You can view the project files in the preceding link.

### Evaluation
In order to create something with a story such as Uncle and the more complex system of generation behind it, it would likely be necessary to use both a detailed narrative plan and a system plan. However, as the story for Getting Back Out There, while more developed than Woodland Wanderings, remained relatively simple, the spreadsheet was sufficient for this particular project.

Obviously Ubisoft levels of content variation aren’t possible, but the level of control over recorded variables and player selections offered by Ink makes it very easy to present content according to specific rules and conditions to aid both cohesion and variation. 
