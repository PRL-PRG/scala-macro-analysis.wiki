date:
03 April 18

minuteman:
Luke

Attendance:
Luke
Ryan
Filip
Borja
Jan

minutes:

- can't use implicit framework to get macros, it's not supported

-- only certain macros are supported

-- not likely that Paradise is supported

- we can probably get most of what we need from metadata+syntax

-- parse AST from corpus (corpi?) 

-- first by grep (too low-level) and perhaps go for type macros as that would be easy to instrument

- multiple approaches to macros

-- two approaches 

-- Parreaux et. al paper

-- majority of code is Def macros, Paradise + (Maybe annotation)

-- if we want to a plugin, worry about the majority case

- but what data do we want?

-- outcomes: 2 directions:

1. Risks of changing (breaking?) legacy - break mitigation
2. Inform designers - what is useful? what is painful? give real use cases

- we should get some concrete examples of problems too
-get data early too

ACTION:
1. (Filip) Setup git repo (maybe fork Ryan wiki)
https://github.com/rmculpepper/scala-macro-survey
2. (All) Figure out the questions we want to ask

--there is no real amount of code, point to problems in current code

--revise 2 approaches etc... to find pinpoints in problems of old papers

--ie we care about def macros and paradise most (even if slowly deprecated)

--brainstorm what we want on wiki to get 'true' answer.

i) Why do we care? what do we want to keep/remove

ii)artifacts? anything we can simplify/deprecate 

iii)find out things experts also want to know

--then we compromise and find what is feasible to measure and give concrete examples

--get the easy data first, find use cases

3. (Luke?/All) Talk to experts, ask questions

--Olaf, Eugene, maintainers (Olaf +1)?

--find out their major pain points in Scala

--Intro Luke

--Olaf has done a shallow study of macro usage, perhaps improve and innovate

--limited to Scalameta AST parsing, maybe doesn't work with paradise

--find out things we would like to know

--maybe merge into Scalacentre/compiler/other sometime later

- (Jan, Ryan?) Recommend some papers on studies like this so we know what we are doing? give a good outline of what sort of thing to look for, hypothesis testing etc... 

4. Actually doing the study and implement

AOB: None

