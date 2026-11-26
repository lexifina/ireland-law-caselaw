# Ireland: case law

Judgments of the Irish courts as the Courts Service publishes them on <https://judgments.courts.ie>, one file per
judgment and one commit per judgment, dated noon Europe/Dublin on the day the judgment was delivered.

Private. Companion to [lexifina/ireland-law](https://github.com/lexifina/ireland-law) (legislation).

## Layout

```
<court>/<year>/<month>/<neutral-citation>-<title>.md
```

Courts: `supreme-court/`, `court-of-appeal/`, `high-court/`, `court-of-criminal-appeal/`, `central-criminal-court/`,
`special-criminal-court/`, `circuit-court/`, `district-court/`. A month folder holds at most about 150 judgments.

Each file starts with the title, the neutral citation, the court, the judge, the day delivered and the page on
judgments.courts.ie, then the text of the judgment. The text comes from the Courts Service's own DOCX file, or the
text layer of its PDF where there is no DOCX. Nothing is read by OCR; a judgment with neither is left out.

## Commits

- Author: the court. Committer: Lexifina.
- Date: noon Europe/Dublin on the day delivered.
- Trailers: `Delivered`, `In-force` (the same day), `In-force-basis`, `Neutral-citation`, `Source` (the judgment
  page, then the document read).

## Left out

Protected cases are not copied: family law, child care, adoption, guardianship, child abduction, wardship, mental
health and assisted decision-making cases, cases under the Children Act 2001, cases heard in camera and cases with
anonymised parties. They are recognised by the title and by the first pages of the text; the runner keeps only their
number on judgments.courts.ie and the reason, outside this repository.

## Licence

See [LICENSE](LICENSE).
