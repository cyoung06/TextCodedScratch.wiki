# Music Module

Music module contains blocks defined in Music Extension

Music module can be imported via 

```
Require "Music";
```

## Defined Functions

`Music::playDrum(drumidx: Text, beats: Text)` : play drum `drumidx` (drum idx) for `beats` beats

`Music::getTempo()` : get Current Tempo (Expression only)

`Music::rest(beats: Text)` : rest `beats`

`Music::setInstrument(instidx: Text)` : set Instrument to `instidx` (instrument index)

`Music::setTempo(tempo: Text)` : set Tempo to `tempo`

`Music::playNote(noteidx: Text, beats: Text)` : play `noteidx` (note idx) for `beats`

`Music::changeTempoBy(tempo: Text)` : add `tempo` to Tempo 

## Defined Drum Indexes

1. snare
2. bass drum
3. side stick
4. crash cymbal
5. open hi hat
6. closed hi hat
7. tambourine
8. hand clap
9. claves
10. wood block
11. cowbell
12. triangle
13. bongo
14. conga
15. cabasa
16. guiro
17. vibraslap
18. cuica

## Defined Instrument indexes

1. piano
2. electric piano
3. organ
4. guitar
5. bass
7. pizzicato
8. cello
9. trombone
10. clarinet
11. saxophone
12. flute
13. wooden flute
14. bassoon
15. choir
16. vibraphone
17. music box
18. steel drum
19. marimba
20. synth lead
21. synth pad

## Note indexes

0. C Octave 0
1. C#
2. D
3. D#
4. E
5. F
6. F#
7. G
8. G#
9. A
10. A#
11. B
12. C Octave 1
13. D
14. D#

.... and so on

## Defined Events

N/A
