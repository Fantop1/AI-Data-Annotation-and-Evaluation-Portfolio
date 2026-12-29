# Audio Annotation Guidelines

## 1. Purpose

These guidelines define how audio recordings should be reviewed, transcribed, and annotated. The aim is to produce accurate, consistent, and useful annotations for speech- and audio-based AI training.

## 2. General Annotation Principles

- Listen to the complete recording before beginning annotation.
- Use the audio as the primary source of evidence.
- Do not guess words, speakers, or sounds that cannot be identified confidently.
- Preserve the speaker's original wording.
- Maintain consistent formatting throughout the dataset.
- Review completed annotations against the original audio.

## 3. Speech Transcription

- Transcribe spoken words as accurately as possible.
- Preserve the original language and wording.
- Do not rewrite speech to make it more formal or grammatically correct.
- Include meaningful repetitions and filler words where they are audible.
- Use punctuation to make the transcription readable without changing its meaning.
- Mark unclear speech as `[unintelligible]` rather than guessing.

## 4. Speaker Identification

- Assign a unique speaker ID to each identifiable speaker.
- Use consistent IDs throughout the recording.
- Use `Speaker_1`, `Speaker_2`, and so on.
- Do not create a new speaker ID when an existing speaker resumes speaking.
- Use `Unknown` when the speaker cannot be identified confidently.

## 5. Timestamping

- Record the start and end time of each speech segment.
- Use the format `HH:MM:SS`.
- Timestamps should correspond as closely as possible to the actual audio.
- Avoid overlapping timestamps unless the speakers genuinely talk over one another.

## 6. Non-Speech Sounds

Identify relevant non-speech vocalizations and environmental sounds.

Examples include:
- Laughter
- Coughing
- Sighing
- Crying
- Applause
- Background music
- Traffic noise
- Door sounds
- Animal sounds

Use clear, descriptive labels. Do not classify a sound more specifically than the recording allows.

## 7. Audio Event Classification

- Identify the main audible event or sound category.
- Distinguish speech from non-speech audio.
- Record background sounds when they are relevant to the annotation task.
- Do not invent events based on assumptions about the recording.

## 8. Quality Review

Before marking an annotation as complete, check that:

- The transcription matches the recording.
- Speaker IDs are consistent.
- Timestamps are reasonable and correctly ordered.
- Non-speech sounds are accurately described.
- Unclear audio has not been interpreted through guesswork.
- Required fields are completed.
- The annotation is consistent with these guidelines.
