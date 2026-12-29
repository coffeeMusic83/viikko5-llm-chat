# Moving the chat from the cloud to a home server

The course servers (CSC cPouta) close on 1 January 2027, so I moved this chat to an old desktop computer at home.
I did the work step by step, using guides and an AI assistant. This page tells what I did and what I learned.

## 1. Choosing the computer

I measured the speed of the language model (gemma3:1b) on two old computers before choosing one.

| Computer | Processor | Memory | Speed |
|---|---|---|---|
| HP laptop | AMD E1-6015 | 8 GB | 2.7 tokens/s |
| Acer desktop | Intel i3-3220 | 8 GB | 13.3 tokens/s |

The laptop was too slow for a chat, so I chose the desktop.

## 2. Steps

1. Backed up the cloud server and checked the copies with SHA-256 checksums
2. Installed Ubuntu Server and turned on the firewall (SSH and HTTP only from the home network)
3. Installed Nginx, MariaDB and Ollama. MariaDB and Ollama listen only on localhost
4. Created a database user for the app and deployed the app with the script in this repository
5. Turned off the automatic deploy to the cloud. The home server now fetches new versions itself
6. Limited requests to the chat API in Nginx: 6 per minute per IP address, with a burst of 3
7. Removed the old access tokens and the DNS name that pointed to the cloud server

## 3. Problems and what I learned

**"Database error" after the move.** The page opened, but sending a message failed. I checked the length of the
password in the settings file without showing the password. It was 50 characters and should have been 48:
two extra characters had been left around it.

**The reason was not in the log.** The app showed only "Database error", which is right for visitors, but the log did
not tell the reason either. Now the app logs it. I tested this by stopping the database on purpose:
the visitor still sees a short message, and the log shows `Connection refused`.

## 4. Tests

| Test | Result |
|---|---|
| 10 fast requests to the chat API | 4 accepted, 6 stopped with status 429 |
| Connecting to the app and the model from another computer | Connection timed out |
| Opening the page through Nginx | 200 |
| Database stopped | Short error for the visitor, reason in the log |

## 5. Next steps

The chat is open only in my home network. Before opening it to the internet I will move the server to its own
network behind the firewall, so that it cannot reach the other devices at home.
