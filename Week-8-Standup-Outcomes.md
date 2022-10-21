# Week 8

In this week, we conduct research through interview to identify the problem in dating and learning the behaviour of online daters

### User Interview
Here's the summary of the important highlights from the interview:
* Majority people use Bumble to find a date
<img width="470" alt="image" src="https://user-images.githubusercontent.com/68915507/197112122-f2cb3f3e-73c7-493b-a369-8bc571e575a2.png">

* The motivation to use dating apps is dominated with the reason of feeling lonely and would like to find someone to talk.

* Half of the respondents feel not compatible with their match
<img width="359" alt="image" src="https://user-images.githubusercontent.com/68915507/197090648-d217660c-0d5e-4116-b44f-92f216201caa.png">

* We try to classify the reasoning regarding this issue and the reasoning behind it is most of the respondents feel that the person they're not somehow connected with the match when they started chatting

After the interview, we try to formulate the dating problem specifically and find out that **the lack of compatibility in online dating is caused by the unsatisfied interaction between daters**

Then we continue to conduct further study to find out the root cause of the low satisfaction while interacting between online daters. We use academic research evaluation to help us find the answer. Here's the following result

### Academic Research Evaluation
1. From the Side of Both Relationship Initiator and Responder: The Importance of Look and Geographical Distance in Online Dating - Qi Zhang, Chee Wei Phang, Cheng Zhang.
* This paper suggested that visual cues are important when first initiating a relationship and can impact their willingness to further develop the relationship. The matching hypothesis claims that people with a similar level of physical attractiveness are more likely to form a relationship. However, in the context of online dating applications, the initiator tends to send requests to people with a higher levels of physical attractiveness than them. They are less restrained when online dating, to maximise the opportunity to seek more attractive individuals as much as possible. In contrast, for the responders, they tend to respond to responders with similar physical attractiveness than them. Research indicates that people with similar matched physical attractiveness are more likely to form a long-standing relationship

2. Understanding the role of faces in person perception: Increased reliance on facial appearance when judging sociability - Bastian Jaeger, Anthony M. Evans, Mariëlle Stel, Ilja van Beest
* People spontaneously infer personality traits from facial appearance even though these inferences are often inaccurate. Studies showed that people believe that personality traits are reflected in facial cues. For example, a smiling person does not only be seen as happy but also as warm and trustworthy. Slightly upturned corners of the mouth occur due to natural variation in facial appearance is also being treated as warm and trustworthy. From research conducted in this paper, sociability (warmth, friendliness, likeability) was believed to be more reflected in facial appearance than morality (trustworthiness, honesty, sincerity) or competency (competence, intelligence, skillfulness). Participants were also more confident when judging sociability, as well as the accuracy of their judgements. In the hiring context, photographs were valued more when employers are looking for a sociable employee. In the online dating context, if people are seeking people that are sociable (warmth, friendliness, likeability), visual appearances play an important role

3. “It’s all outward appearance-based attractions”: A qualitative study of body image among a sample of young gay and bisexual men"- Alvin Tran, Justin A. Kaplan, S. Bryn Austin, Kirsten Davison, Gilberto Lopez & Madina Agéno 
* The ideal male bodies are muscular and lean. There are significant levels of body dissatisfaction among gay and bisexual men. Gay men experience more dissatisfaction with specific body parts, like waist and arm size. Online dating apps became potential sources of body shaming, racism, and colourism. Gay and bisexual men have significantly higher prevalence of eating disorders than heterosexual men as they strive to have the ideal men body. Minority Stress Model suggests that gay and bisexual men exposed to stressors (minority stressors of internalized homophobia, stigma, and experiences of discrimination) report higher body dissatisfaction. Objectification Theory suggests that they become preoccupied with how their bodies look as opposed to how they function, promoting body shame and disordered eating behaviours. Mobile dating apps rely heavily on picture-sharing may result in body dissatisfaction via Objectification. From research results, nearly all then men desire to change their body weight and shape. Over half of the men in the participants experienced at least one experience of racial/ethnic discrimination or body weight and shape discrimination on mobile dating apps.

From this research, we conclude that the low satisfaction while interacting between online daters is because of the physical appearance judgement that affects daters to swipe. We also conduct further interviews to validate our findings. Here are the findings

* majority agree that appearance affects their decision to swipe people
<img width="212" alt="image" src="https://user-images.githubusercontent.com/68915507/197117711-9e3032c6-475e-494e-8f4d-3214e87fe90c.png">

* majority of respondents state that the average chat only lasts a few days
<img width="225" alt="image" src="https://user-images.githubusercontent.com/68915507/197117963-1bb0795d-db2c-4901-94ae-6fb35aa66463.png">

After that, we come up with requirements for the dating app's feature
1. **Blurred Image List** - to view potential match from the profile description and prompts without knowing the detailed image of the match since it’s blurred. This feature is aimed to prevent physical judgement as it is mentioned from the interview findings that physical apperance affect someone’s interest. Therefore this feature highlights profile description and prompts since it represents someone’s characteristics.
2. **Semi Anonymous Chat** - to send text message with match without knowing the face of each other. The user only can reveal the face when the each user has interacted for certain amount of time, because according to the interview average chats only last few days which is not quite enough to enhance compatibility between two individuals.

Detail of the requirements : [requirement](https://docs.google.com/document/d/1PT8XTWN4JtHl7Y2qmrsnLK1xkZ93URbLqCumyOqyKx0/edit)