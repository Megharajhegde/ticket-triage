# OpenEnv: Ticket Triage Environment

## Environment Description & Motivation
Customer support teams spend thousands of hours manually reading and assigning incoming tickets to the correct departments. This environment simulates that exact real-world business process. The agent must read a queue of customer inquiries, interpret the user's intent and urgency, and assign the correct department and priority level. 

## Action and Observation Spaces
* **Observation Space:** A list of `pending_tickets` containing the ticket ID and the raw text from the user. It also shows `processed_count` and `remaining_count`. (Hidden from the agent are the ground-truth answers).
* **Action Space:** A JSON/Pydantic object requiring:
    * `ticket_id` (str)
    * `department` (str): Billing, Tech, Sales, or Refunds.
    * `priority` (str): Low, Medium, or High.

## Tasks and Difficulty
1.  **Task 1 (Easy):** 1 Ticket. Blatant keywords ("charged twice" -> Billing).
2.  **Task 2 (Medium):** 3 Tickets. Requires basic semantic understanding of SaaS business functions.
3.  **Task 3 (Hard):** 5 Tickets. Includes complex, multi-intent requests (e.g., a billing issue caused by a technical glitch, where the technical fix takes priority) and angry users. 

## Reward Function
The reward function provides dense, partial signals:
* `+0.5` for correct department assignment.
* `+0.5` for correct priority assignment.
* `-0.1` penalty for invalid formatting or hallucinated ticket IDs.
Scores are normalized to a `0.0 - 1.0` scale by the task graders.

## Setup and Usage Instructions
1. Clone the repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Export your API key: `export OPENAI_API_KEY="sk-..."`
4. Run the baseline: `python baseline.py`
5. To test with Docker:
   `docker build -t openenv-ticket .`
   `docker run -e OPENAI_API_KEY=$OPENAI_API_KEY openenv-ticket`
