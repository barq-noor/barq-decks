# barq-decks

PPTX lesson decks for the Barq library (Oman MoE curriculum).

## Structure

decks/SUBJECT/GRADE/SEMESTER/PACK-NN.pptx

- SUBJECT: math, arabic, english, ...
- - GRADE: g5 to g12
  - - SEMESTER: s1 or s2
    - - PACK: the library pack id, e.g. math-g7-s1
      - - NN: lesson number in the pack, 2 digits, e.g. 03
       
        - Example: decks/math/g7/s1/math-g7-s1-03.pptx
       
        - ## Linking from a pack (barq-library)
       
        - In the lesson's files list:
       
        - {"u": "https://raw.githubusercontent.com/barq-noor/barq-decks/main/decks/math/g7/s1/math-g7-s1-03.pptx", "t": "DECK TITLE", "k": "pptx", "b": "content"}
       
        - Keep each deck under 100 MiB (GitHub hard limit).
