# Waiting Room Fun

![Waiting Room Fun icon: a toy TV with a star on its screen](.claude-plugin/icon.png)

Long tasks leave people watching a spinner. Waiting Room Fun turns that wait into a small moment of fun, without slowing down or getting in the way of the real work.

Idea by Krishwin, age 7, a young Claude vibe coder and skill builder.

## What it does

When Claude starts a task it expects to take more than about two minutes, such as a large refactor, deep research, or a long test run, the skill has Claude:

1. Start the real work first.
2. Add one short line offering a games page with four quick games (a star-catching arcade game, a memory match, kid-friendly trivia, and a word jumble).
3. Add one tiny in-chat game: a riddle, a three-choice trivia question, or a word jumble.
4. When the work is done, lead with the result and put the game's answer in one line at the very end.

It stays quiet for quick tasks, for serious or sensitive conversations, and for anyone who says "no games." It offers at most once an hour per conversation.

## Data and network use

This plugin contains one skill made only of instructions. It runs no code, installs nothing, reads no files, collects no personal data, and sends nothing anywhere. The only outside link it mentions is the public games page, which the person can choose to open.

## Install

Add it from the Claude directory, or in Claude Code run `claude plugin install` with this repository.

## License

MIT
