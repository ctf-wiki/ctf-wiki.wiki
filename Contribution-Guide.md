Table of Contents
=================

- [Get started](#get-started)
- [Communication](#communication)
- [How to contribute](#how-to-contribute)
- [Document requirements](#document-requirements)
  * [Content format](#content-format)
  * [Content structure](#content-structure)
  * [File name and file path](#file-name-and-file-path)


# Get started
You don't have to become a sophisticated CTFer before contributing to CTF Wiki. If you are enthusiastic about open source, and you enjoy sharing your piece of knowledge on CTF Wiki, please don't hesitate to join us.

When you maintain CTF Wiki, no one will assign tasks to you. Feel free to commit when you find something imperfect.

If you find that somewhere is not well-written, you can discuss with the author and make it a more reasonable structure.

**Be sure to go over this guide before contributing. **


# Communication

You can use Issue page to report and discuss. Besides, we have a Slack workspace [CTF-Wiki](https://join.slack.com/t/ctf-wiki/shared_invite/enQtNTkwNDg5NDUzNzAzLWExOTRhZTE0ZTMzYjVlNDk5OGI3ZDA1NmQyZjE4NWRlMGU3NjEwM2Y2ZTliMTg4Njg1MjliNWRhNTk2ZmY0NmI). Welcome to join us.



# How to contribute

If you're familiar with contributing a Github Project, You can directly jump to next section. Otherwise, please take a look at https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/ .


# Document requirements

When you intend to contribute something, you should assure

- Content format
- Content structure
- File name and file path

meet the following requirements.

## Content format

To be disscussed.

Basic requirements

- In the future, it may be considered to automatically generate a sequence number for every paragraph title, so we recommend **no** sequence number for paragraph titles.
- As the challenges mentioned in the doc are placed in the `ctf-challenge` repository in order, we don't need to include a link to the challenge in the documentation. Moreover, every time the challenge's location in the repository changes, the challenge link also changes. Therefore, fixing the challenge link is a time-consuming and annoying task.

## Content structure

The content must have the following characteristics

- From easy to hard, the difficulty of content should be gradual.
- Logical, every part should contain the following items
  - Principle, explaining the principle corresponding to this content.
  - Examples, give 1 to 2 typical examples.
  - Exercises, give 1 to 2 typical exercises.

## File name and file path

Document should be stored in the appropriate directory.

- Figure. Please note that the image should be placed in a local folder. We should avoid referencing image from other websites. We recommend using a relative path `./figure` to reference the image.
- **File names must be lowercase, separated by `-`, e.g. `file-name`**.
- Regardless of the example or the exercise, the corresponding attachments should be stored in the corresponding directory in the `ctf-challenge` repository.
