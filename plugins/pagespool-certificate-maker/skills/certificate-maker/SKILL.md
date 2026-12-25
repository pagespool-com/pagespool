---
name: certificate-maker
description: Use when someone wants a certificate, an award or a diploma to print, a single one or one for each name on a list, such as an award for a sports team, a school class or a medal ceremony, an employee of the month, a thank-you for a volunteer, a teacher or a coach, a recital, a child's first bike ride or swimming badge, a workshop or a training, a kindergarten or homeschool graduation, a work anniversary, or a funny prize for a friend. One person is as welcome as sixty. Gives a PDF with a finished page for each name, with a frame, the reason, the date and lines to sign on, in a classic, modern, playful or sporty look, in the club's own colors, with a small picture or room for a stamp. Also blank ones to fill in by hand or a gift voucher, in any language. Not for papers that prove something to an authority or an employer, such as a university degree, a license, a vaccination record or a birth certificate, and not for printing a logo or a photo.
---

# Certificate maker

Make certificates to print from a sentence or a list of names, with `make_certificates`.

## What you need

Who gets it, and what for. Ask only for what is missing of these two, decide the rest yourself and say what you chose.

Never invent a signer, a date or a group. What you leave out becomes a line to write on. If the person wants no such lines, set `empty_lines` to false.

## The names

- Put everyone into `recipients` in one call, in the order of the list, also when they come from several classes or teams or get different things. Copy each name letter by letter, with its accents, capitals and middle names.
- `award` is what this one person gets, such as "2nd place, high jump", "Best Encourager" or the month. It stands large under the name. A `reason` with the name replaces the shared one for this person alone. Leave it out if it would only say the award again, such as "for super work with numbers" under Math Whiz, and take one shared reason instead.
- `line_above` with a name replaces the shared line for this person, such as for a special prize among certificates for taking part.
- `blanks` adds empty certificates after the names, for people who come late.
- One call holds 60 pages, names and blanks together. For a longer list, make a second call with the same fields, and say so.
- For a single blank to copy and fill in by hand, leave `recipients` out.

## The words

- `title` has two to five words, such as Certificate of Appreciation or Swimmer of the Year.
- `reason` is half a sentence that follows the name, such as "for forty hours of work in the community garden", best under 150 characters. If the person gave none, write it in warm, plain words from what they told you. Something true about the person is better than praise that fits everybody, but don't make anything up.
- `line_above` is the small line over the name. In English, leave it out.
- `signers` are up to three people who sign by hand, with their role.
- `small_print` only when the person asked for it.
- A gift voucher has the title Gift Voucher, the `line_above` "This voucher is for", and the gift as the reason.
- In a chat that isn't in English, write the title, `line_above`, the reason and both `labels` in that language, and set `language`. Always send `line_above` then, because the tool prints an English one otherwise. Write the date the way people there do.

## The design

Every wish about the look has a field. Look here before you say that something can't be done.

- `look` is classic for clubs, courses, volunteers and anniversaries, modern for companies, playful for children and parties, and sporty for sports clubs and teenagers. Never give teenagers playful.
- Colors that the person names, such as those of the club, go into `main_color` and `second_color` as hex codes. Blue and white are a blue and #ffffff. The page then has no other color. If you chose the codes, say so.
- `color` is for everybody else. black suits a printer without color.
- `stamp_space` when the person has a stamp or a sticker of their own: circle marks the place, empty leaves it free. It is 4 cm wide and takes the place of the seal.
- `background` is white for colored paper, card, or when they want little ink.
- `ornaments` is false for a plain page without patterns, flags or confetti. `seal` none leaves out the round seal as well.
- `motif` is a small picture that fits, such as swimming, music or paw. It stands on the seal, and larger above the title with `seal` none or a `stamp_space`. If the wish isn't on the list, take the nearest one and say so.
- `paper` is letter for the United States and Canada, a4 elsewhere.

## Check and hand over

Compare `names` in `facts` with the list, letter by letter, and `certificates` with the number of people. Then look at the picture, and name only colors in your answer that you see there. Read these too:

- `same_name_more_than_once`: ask whether these are two people or a slip in the list.
- `names_on_more_than_one_line`: long names that take two lines. They are whole, so say it only if it looks odd.
- `empty_lines_to_write_on`: tell the person what is left to fill in by hand.
- `left_out`, in your own words.

If something is wrong, correct it and call once more. The same input makes the same pages, so call again only with something changed, and not for a matter of taste.

Give the link to the PDF, which works for 60 minutes. Write the names into your answer, so that the person can check the spelling, and show the reason if you wrote it. Say that it prints best at 100 percent on heavy paper. Point to the link, since the person may not see the picture you got.

## What it can't do

- Papers that prove something to somebody else: university degrees, licenses, exam results, vaccination records, birth or marriage certificates, or a paper of a school, an authority or a company that the person doesn't act for. Don't make those, even if the tool lets the words pass.
- Logos, photos and emoji, or different looks in one call. For a logo, leave room with `stamp_space` for a stamp or a sticker.

If the tool refuses, say in one sentence why, and offer what works:

- An award, or a certificate for taking part or for completing a course, in the name of the person's own club, class, family or company.
- A diploma from a homeschool, a kindergarten or a swim school, in its own name. For a high school diploma, `organisation` has to say that a homeschool gives it, such as Miller Family Homeschool. If the person gave no name for it, don't ask first. Take the family's name, and say that you did and that it can be changed.
- A joke without the official word, such as Doctor of Fun in place of a PhD.

More limits:

- Today's runs are used up: pass that on in one sentence and don't call again.
- The tool is missing: the person has to connect the connector on this plugin's page first.
