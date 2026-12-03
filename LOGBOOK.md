# Logbook — Designing Human Agency in AI Systems (INF2573)

**Author:** Aidan Blackmore
**Team project:** The Gathering
**Group Number:** 4

> A running individual record kept alongside the team project. Each entry ties the week's reading to a decision the team actually made, gives an honest account of my own contribution, reasons about the macro/systemic implications of what we're building, and discloses any AI use. Claude Opus 5.5 was used to create and organize this document. All entry writings are my own; Claude was used only for minor typo and wording fixes in entries.

---

## Entry index

| # | Week | Date | Reading(s) | Team decision linked |
|---|------|------|------------|----------------------|
| 1 | 2 | Thursday, September 17, 2026 | The North Star Playbook | Chose a phone-based, Jackbox-style narrative party game; set North Star metric: friend groups engage in meaningful shared experiences |
| 2 | 3 | Thursday, September 24, 2026 | Opportunity Solution Trees by Teresa Torres | Aligned on non-leading interview questions; set OST outcome: help friends learn more about each other through shared, low-pressure interactive experience |
| 3 | 4 | Thursday, October 1, 2026 | A Framework for Design Thinking by Alex Ryan | Built a local phone-connected prototype; mapped the product’s wider system; left open AI use and offline vs. online |
| 4 | 5 | Thursday, October 8, 2026 | Quick Reference: Basic Pretotyping Techniques by Tina Seelig and Alberto Savoia | Put the MVP online with Vercel, Supabase and PostHog; shifted direction to increase immersion after testing showed basic story choices were boring |
| 5 | 6 | Thursday, October 15, 2026 | Guidelines for Human-AI Interaction by Amershi et al. | Focused on one Victorian murder-mystery story with a hidden murderer, mini games and player-answered questions; held off on adding AI features |
| 6 | 8 | Thursday, November 5, 2026 | Human-Centered AI by Ben Shneiderman | Chose a submarine setting for the next story; added clearer phone/screen cues after usability testing; explored tapping and timing mini-games |
| 7 | 9 | Thursday, November 12, 2026 | Your AI Product Needs Evals by Hamel Husain | Chose an AI character generator over AI-generated settings; early tests surfaced content and default-appearance issues, showing the need for evals |
| 8 | 11 | Thursday, November 26, 2026 | Atlas of AI by Kate Crawford | |

---

## Entry 1

**Date:** Thursday, September 17, 2026

- Our group brainstormed potential project directions all agreeing on the vision of creating an interactive experience for people to get to know each other better. After brainstorming several ideas such as an event planning or finding application we were unanimously intrigued with the idea of making a game as a social experience where users’ choices matter and create that shared experience from a narrative. I suggested utilizing phone functionality similar to Jackbox style party games since it is a quick and universal way to get everyone on board with playing, even if they are not necessarily a “gamer.” The other main inspiration from a narrative branching perspective is Dungeons & Dragons or choose-your-own adventure books.
- We agreed upon a general North Star metric of “Friend groups can engage in meaningful shared interactions and experiences through the product” while following along the framework outlined in the readings. Input metrics included engagement (such as number of participants per session and interactions completed), level of interaction personalization, and continuity of the shared experience (users exploring other narratives beyond the first they experience). In terms of opportunities, we aimed to make it easier for all players to participate rather than simply having someone left on the sidelines as well as increase opportunities for reveals, surprises, and group discussions. Interventions would be the consideration that every player can make at least one choice per round and dynamically adjust the plot based on the previous round’s voting results. Being able to save the progress and outcomes would likely be key moving forward.

## Entry 2

**Date:** Thursday, September 24, 2026

- Today, we quickly drafted interview questions without AI assistance to interview random participants to find value and opportunities for our project. We synthesized those findings with Claude and further utilized AI tools to develop those findings into an opportunity-solution tree as explored in this week's readings.  I conducted one interview and handled the synthesizing of the findings. Our team initially had some disagreements over which questions to ask participants in the interview but ultimately aligned on questions that were not leading and allowed participants to speak openly in the related topic areas.
- In considering the framework for Opportunity-Solution Trees, we determined our outcome as “Help friends learn more about each other through shared, low-pressure interactive experience.” Some of these opportunities found from our interviews and research included: 1. Friends can run out of things to talk about or disengage during longer hangouts, 2. Friends can learn more about each other by seeing how they behave in unfamiliar situations, 3. People who do not identify as gamers still want social experiences that are easy to join, and 4. Friends need recurring shared moments to keep relationships active and connected. Some examples of solutions that address these opportunities include no complex controls or reflex-based gameplay, creating episodic scenarios that groups can return to, creating scenario-based conversation prompts or unexpected story events generated by AI.

## Entry 3

**Date:** Thursday, October 1, 2026

- I created with Claude a basic prototype of the product that worked locally and had considered our initial functionalities. Players could connect via their phones and their answers would determine story outcomes. The connectivity and controls were seamless, and we knew this was a good start for further creating the product. But still we were unsure how best to integrate AI, if at all, and whether the product could be handled entirely offline, locally on the user’s device after a download to save game data or operate online through a database. We also were unsure whether players would truly be engaged with the story and how to eventually incorporate more immersive elements like visuals and sound. All of these considerations coupled with the prototype we had left us feeling a bit overwhelmed and a bit lost with whether we could pull it off.
- With AI assistance, we created the system diagram in which our product exists. The product consists of a shared screen, the game backend, and phone controls. AI components may consist of scenario generation, consequences & narration, summaries, and callbacks. Data would consist of individual choices, session history and potentially group stats. The product would exist within the system of our organization (our design team, AI model provider if used, and content), which exists within the broader, long-term scope outside the room, such as friends not at game night and how friendships evolve over time. Systemic design thinking would mean we must consider all of these elements in which the product exists to better serve our users. With this foundation in place, we could more easily adapt our product as needed or consider new opportunities or directions.

## Entry 4

**Date:** Thursday, October 8, 2026

- Today we heavily considered what analytics we needed and set up both Vercel and Supabase hosting followed by PostHog for analytics. We are still facing some difficulties with integrating these smoothly but have noted strong progress since last week. We continue to iterate on our design but still need a more cohesive narrative and some sense of visuals and audio to add before further testing.
- The initial “prototype” that I had previously built and mentioned more so matches the definition of an MVP per Pretotyping Techniques. It was a first iteration of the product with absolute minimum features. This made a testable version for early feedback. This proved to be absolutely necessary as, after adding analytics and putting our platform online, professor feedback and our own internal testing pointed to the fact that we needed to expand and shift our direction. At this point the bare basic mechanic of choosing story options proved boring and did not necessarily lead to discussion, only funny moments. But this did not align with our North Star metric. We needed to increase immersion and consider further game elements.

## Entry 5

**Date:** Thursday, October 15, 2026

- Following a whirlwind amount of work, we homed in and focused on one good story experience before considering others. Each of us experimented in our own local files to brainstorm gameplay elements to add. We had aligned only on the idea that it would be interesting for an element of deception to be at play, so one player could be a “murderer” in a murder mystery party, and the others have to vote on who they think the murderer is before they eliminate the other players. I focused on creating the interface and interactions that determined on a player’s phone whether they would be a detective or the murderer, including icons and visual cues. A Victorian murder-mystery setting seemed like the obvious setting area to explore first. Other group members focused on creating immersive visuals and sound design. In particular, I tested many of the narration elements and volume controls to ensure consistency. The group aligned on several mini games and a mechanism for guessing who the murderer is based on questions that players answer at the start of the game session. This way, players may be forced to learn more about each other if they don’t know each other well or use information they already know about their friends to see if the information aligns. The murderer also can forge this information to make it seem like the answers pointing to them may refer to another player. These should address the concerns we had the weeks prior and create fun memories and replayability.
- At this point, while we were creating the product together with and through AI, we did not yet have or necessarily need to incorporate AI elements into the product. We were a little hesitant to consider this as it did not seem entirely needed, nor did we want to spend potential money on properly incorporating agentic elements. Nonetheless, many aspects of the Guidelines for Human-AI Interaction proved relevant to our decisions and product development such as “Match relevant social norms” building the guessing mechanics and answers based on previous mental models from playground games like Werewolf or video games like Among Us. “Remember recent interactions” would also be crucial as written user content elements needed to be used throughout the entirety of the game experience to build upon each mini-game round.

## Entry 6

**Date:** Thursday, November 5, 2026

- Following the midterm presentation and feedback from usability testing sessions that I ran with groups of four players, we started developing the next story for users to dive into as one of our major next steps. We initially considered a sci-fi setting but felt it too close to another competitor. Instead, we opted to explore a submarine and aquatic setting. Concurrently, we also started brainstorming how we could improve the user experience to make intended interactions clearer. We found from testing that players often didn’t know when to look back at their phone or back to the shared screen, so we increased those signals. We wanted to integrate haptic elements such as vibration cues but also found that immediately implementing them was inconsistent. In particular, I was taking the helm on figuring out how to incorporate more immersive elements such as potentially adding visual cues to players being in certain rooms shown on the shared TV. One major issue we were still left with was how to create different mini-games from the first game mode, Marlowe Manor, that were equally approachable and could use user-generated questions. We did not want to simply reskin the first game, but make the gameplay somewhat distinct and worth playing in “addition to,” rather than “instead of.”
- In Shneiderman’s text, he describes room to build upon the “Eight Golden Rules” with an HCAI pattern language. The third describes “Steer by way of interactive control panels” enabling users to steer through interactive controls such as buttons, sliders, and other controls placed on “maps, rooms, or imaginary spaces” (p. 77). We took this into consideration when brainstorming new mini games as Marlowe Manor games were primarily text based. We explored how we could incorporate more tapping and timing elements that fit the theme of a submarine.

## Entry 7

**Date:** Thursday, November 12, 2026

- Although we had mostly settled on not needing to incorporate AI into the product itself, feedback from professors indicated that it would be highly beneficial to consider for taking our product to the next level and would need proper evaluation methodology. We considered the possibility of taking the shell of our mini games and allowing users to generate the setting of their choice, but we also knew that doing this would ensure a lack of consistency in potential usability and less seamless of an onboarding experience as it would take a long time for the program to generate the visuals and all other game elements. It was important that we ensured the consistency of the platform while giving users AI tools that were equally smooth and encouraged “fun” when interacting with people. We had previously added a character system where users chose a character at the start of the game mode, they chose to represent them. Instead, we opted to explore an AI character generator so players could create one that closely resembled them or one that was highly imaginative to spark fun conversations or highlight interests.
- I performed a series of preliminary usability tests with friends to push the AI to see if certain parameters would be accepted or not. Sexual elements would not be considered, but some gore elements which may not be appropriate to the player setting (such as in a workplace) did exist to some extent such as noting a character was “bleeding.” Furthermore, it was found that the AI tended to assume a default in players whether described or not, that they were male, had glasses, and a beard. In doing so, this highlighted the need for consistent evaluation per the Husain reading. By performing more detailed tests, we can further evaluate the quality, debuff the issues, and change the behaviour of the AI to reflect diverse audiences while maintaining a sense of imagination. We still had to determine what the best way of performing these tests would be and defining grading criteria to ensure more consistent desired outcomes.

## Entry 8

**Date:** Thursday, November 26, 2026
