# Design Learning Labs

A Codex skill for turning a learning goal into a self-study course or a hands-on experiment. It guides both the author who builds the materials and the tutor who later works through them with the learner. The skill instructions are written in Chinese.

## From a goal to a course

1. **Define the outcome.** Identify what the learner already knows, what equipment they have, and what they want to be able to do independently.
2. **Discuss a reusable prompt.** Agree on the sequence of questions, exercises, deliverables, and checks. If the learner asks to discuss the prompt first, pause after the draft. Once they ask to build, produce and verify the agreed materials.
3. **Build a path a beginner can follow.** Start each unit with a concrete question and a small example. Introduce prerequisites where they first matter, show the reasoning between steps, and explain each diagram. For a full course, use a single HTML entry point with the lecture text, figures, and paths to the relevant code and assignments.
4. **Hand decisions to the learner.** Begin with a prediction and a guided experiment. Gradually let the learner choose inputs, controls, and follow-up questions. In a research project, use the learner’s pilot results to guide the next experiment and their own data to guide the report.
5. **Verify the learning path.** Follow the published instructions, open the linked materials, and run the example commands. Identify which results were measured and which still need verification on the target hardware.

The author can prepare the entire course in one pass. During tutoring, pause when the next step depends on a prediction, experimental choice, measurement, or draft from the learner.

## Example request

> Use design-learning-labs to help me design a first course on CPU caches. I know Python and can run C programs on my Mac. I want to finish by designing a timing experiment and writing a short report. Let's discuss the prompt first.

Read the complete workflow in [SKILL.md](SKILL.md).
