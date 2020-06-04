# Requirements & MoSCoW

**Job Story**
> "When I'm on the subway with my phone in one hand, I want to be able to send GIF's or images so I can continue chatting with one hand"

The job story is pretty general, and also not really that general. I can split the job story into, chunks of requirements and determine their priorities using the MoSCoW method.

## Requirements
Based on the job story I can write down some requirements for making it work. I'm also going to list requirements for the entire app/project.

**Feature Requirements:**<br>
_Requirements for making the feature work_
- **API (for the GIF's)**
- **Database for storing the messages**
- **GIF's overview/grid**<br>
- **Search GIF with search term(s)**
- **Chat form**
  - Send GIF button
  - Send image button
  - Text input for sending normal messages
  - Use camera option
- **[I/O?](https://techterms.com/definition/io#:~:text=I%2FO,will%20appear%20on%20the%20screen.)**

**Project "Requirements":**<br>
_Requirements for making the app work, aren't required for making the feature. I can fake these requirements/features_
- Log in & Register
- Matching
- User profiles

---

## MoSCoW
> **M**ust have, **S**hould have, **C**ould have, **W**on't have

Now with these requirements I need to specify which requirements have priority over one another. I can achieve this with the MoSCoW method.

The MoSCoW method is used for getting your priorities straight. There are lots of features you could imagine for a feature, but not all can/should be developed.

### Must have(s)
- **API (for the GIF's)**<br>
The feature is based on sending GIF's (or images). I can't manually collect GIF's for the feature to use; someone already did that for me. This why I need to look for an API from which I can retrieve GIF's. The API I have my eye on is the [Giphy API](https://developers.giphy.com/); also used by Tinder.

- **Database for storing the messages**<br>
There is no point in making a chat feature without storing the messages; thus I need to use a database. This is most likely going to be [MongoDB](https://www.mongodb.com/cloud/atlas/lp/try2?utm_source=google&utm_campaign=gs_emea_netherlands_search_brand_atlas_desktop&utm_term=mongodb&utm_medium=cpc_paid_search&utm_ad=e&gclid=EAIaIQobChMIsdHzi7no6QIVwp13Ch3GlAYkEAAYASAAEgIq8fD_BwE)

- **Chat form**
  - **Send GIF button**
  - **Text input for sending normal messages**

- **GIF's overview/grid**<br>
I need away to show the GIF's so the user can pick and send one. This overview will display by default the most popular GIF's.
---

### Should have(s)
- **Search GIF with search term(s)**<br>
- **User profiles**<br>
This isn't a necessity, because the most important thing is that you can send a message and store it in a database. But it's nice to see a name and picture for a person.

---

### Could have(s)
- **I/O**<br>
I/O will make the chat more response. This means that when you send a message, the other will receive it in real time (without having to refresh the page).

- **Chat form**
  - **Send image button**<br>For sending static images stored on the user' device. 

---

### Won't have(s)
- **Chat form**
  - **Use camera option**<br>This is not necessary but something you could imagine being added. It's a won't have because this isn't snapchat.

- **Matching**<br>
This is a feature by itself. This would make it possible for you to match someone, **whom you can message later on**

- **Log in & Register**<br>
This is also a feature by itself.