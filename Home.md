Welcome to the claimarg wiki!

This project is for prototype of claimarg system - a system for structured debates. The goal is to make a prototype, to showcase our vision. Here, we're aiming not for scalability, but for development speed. The system will be hosted on one single server. 

Project description:

Claim-arg: Structured communications. Think x.com, but every message is either claim, or argumentation. Every argumentation is connected to a claim, that it is trying to prove. Every argumentation can have several premises. This structures all claims and argumentations into a graph. When a new user enters the platform, all claims and argumentations are colored gray. User can decide, which argumentations are valid, and which claims are therefore valid. This way we can debate in a much more structured way. It highlights entire logic behind every claim into a visual, easily understandable way. This will bring disagreements from broad level into into the level of disagreeing on very concrete and narrow statements. This will allow to come to consensus much faster.

Description for stage zero: Prototype. 
User can:
- Register
- Post a  claim
- Post and link an argumentation to the claim
- Link other claims as premises for argumentation
- Mark claims and as "It is false", "I don't believe it", "I can't evaluate truthfulness of it", "I believe it", "It is true".
- Mark argumentations as "Claim does not follow from premises", "Idk if claim follows from premises", "Claim follows from premises"
- System highlights contradictions. (For example, if user labeled all premises to a claim as "True", labeled argumentation as "Claim follows from premises", but labeled the claim itself as "False")

Stack:
django,
MySQL,
vanilla typescript without frontend frameworks
