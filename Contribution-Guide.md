Table of Contents
=================

   * [Started](#started)
   * [Communication](#communication)
   * [How to contribute](#how-to-contribute)
   * [Document requirements](#document-requirements)
      * [Document's Content](#documents-content)
      * [Document's Rationality](#documents-rationality)
      * [Document's Storage Format](#documents-storage-format)


# Started
It requires not so much abilities to contributing to CTF Wiki. The key is liking open source, spending time doing it, and sharing with others.

When you beginning maintaining CTF Wiki, there are no assigned tasks. Just do what you want.

If you find that somewhere is not well written, you can discuss with the author and make it a more reasonable structure.

Be sure to read this section before start contributing.

# Communication

This project mainly uses Issue and Slack to communicate. Slack's workspace name is [CTF-Wiki](https://join.slack.com/t/ctf-wiki/shared_invite/enQtNTkwNDg5NDUzNzAzLWExOTRhZTE0ZTMzYjVlNDk5OGI3ZDA1NmQyZjE4NWRlMGU3NjEwM2Y2ZTliMTg4Njg1MjliNWRhNTk2ZmY0NmI), welcome join it.



# How to contribute

See https://akrabat.com/the-beginners-guide-to-contributing-to-a-github-project/ .



# Document requirements

When you intend to contribute something, you should try to make sure

- Document's content
- Document's rationality
- Document's storage format

meets following requirements.

## Document's Content

To be disscussed.

Basic

- It may be considered to automatically generate a sequence number for the paragraph title later, so we do not recommend adding a sequence number to the paragraph title.
- As we placed the challenge mentioned in the doc in the `ctf-challenge` repository reasonably, so we don't need to include a link to the title in the documentation. Moreover, the challenge's location may move at any time, fixing the link is a very time consuming task.

## Document's Rationality

The so-called rationality means that the **content** must have the following characteristics

- From shallow to deep, the difficulty of content should be gradual.
- Logic, every part should include the following content
  - Principle, explaining the principle corresponding to this content.
  - Examples, give 1 to 2 typical examples.
  - Exercises, give 1 to 2 typical exercises.

## Document's Storage Format

Document should be stored in the appropriate directory.

- figure. It should be noted that the image should be placed in a local folder.we  should avoid referencing the outer url. We recommend using a relative path `./figure` to index images.
- **File names must be lowercase, separated by `-`, such as `file-name`**.
- Regardless of the example or the exercise, the corresponding attachments should be stored in the corresponding directory in the `ctf-challenge` repository.