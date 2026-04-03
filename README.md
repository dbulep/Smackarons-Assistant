# 🍡 Smackarons Virtual Assistant

## Conversation Flow Diagram

## Key Features
- Intent-based conversation routing
- Multi-turn dialogue handling
- Recommendation system for user preferences
- Fallback and recovery design

```mermaid
flowchart TD

A[User Input] --> B{Intent Detected?}

B -->|Browse Flavors| C[Show Flavor Menu]
B -->|Flavor Details| D[Provide Flavor Description]
B -->|Place Order| E[Order Flow Starts]
B -->|Pricing| F[Show Pricing Info]
B -->|Allergy Info| G[Provide Allergy Details]
B -->|Events| H[Show Event Info]
B -->|Recommendation| I[Suggest Flavors]
B -->|Unknown| Z[Fallback Response]

C --> C1[Ask: Want details or order?]
C1 --> D
C1 --> E

D --> D1[Ask: Want to order?]
D1 --> E
D1 --> C

E --> E1{Order Type?}
E1 -->|Pickup| E2[Provide Pickup Info]
E1 -->|Event| E3[Provide Event Pickup Info]
E1 -->|Preorder| E4[Guide to Preorder Process]

E2 --> E5[Confirm Order Details]
E3 --> E5
E4 --> E5

E5 --> E6[End / Confirmation]

I --> I1[Ask Preference: Sweet or Tart?]
I1 --> D
I1 --> E

F --> F1[Ask: Want to order?]
F1 --> E

G --> G1[Ask: Need help choosing?]
G1 --> I

H --> H1[Ask: Want to order for event?]
H1 --> E

Z --> Z1[Suggest Options: Menu, Order, Events]
Z1 --> C
Z1 --> E
Z1 --> H

