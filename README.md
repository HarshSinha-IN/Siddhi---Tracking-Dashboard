# Siddhi - Tracking Dashboard

The website Exam notice portal: https://harshsinha-in.github.io/Siddhi---Tracking-Dashboard/

Last dates, exam days, admit cards, answer keys and results for competitive exams in India, on one page. It covers SSC, UPSC, IBPS and other banks, CAT and MBA tests, State PSCs, judiciary, railways, police and teaching exams.

This is an independent site. No exam body, board or bank runs it or is connected with it. AI collects the notices and sums them up several times a day, so confirm on the official site before you apply, travel or pay a fee.

## Files

- `index.html` is the whole site. There is nothing to build.
- `data.json` holds the exams, notices and checks that the site shows. Every check replaces it.
- `telegram.json` holds the answer keys, notices and RTI replies that exam channels posted on Telegram, with a link to each post.
- `team.html` is a private area for the people who run the site. Its data, `team.bin`, is encrypted, so it opens only with a private link.
- `preview.png`, `icon.png` and `favicon.svg` are its pictures.
- `.claude/settings.json` sets how thoroughly the automatic check works.

To try it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000.
