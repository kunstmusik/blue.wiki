_Author: Menno Knevel_

This article is a collection of things that i encounter when working in Blue, and - although maybe being perfectly logical in itself - strike me as being 'odd' or 'non-intuitive'.

1. ISSUE: working to generate Scores with JMask, and wanting to scale the generated values with the Tuning Scale in the Note Processor. Main reasons were that i could easily change the Scale this way AND make use of the the Score Generator. The created Tuning Scale is one where an octave is divided in 24 slices. This still allows to see the notes relative to one another, like the PianoRoll and any other DAW showing a Midi layout of 12-notes-in-an-octave. Only this time 2 times the resolution...

![Properties24Scale](https://user-images.githubusercontent.com/6670911/223716852-9731ed78-9cb8-4b53-b718-4e204149f857.png)

The basic axis = 261.625565. This is an important value as you will see later in this story!


The JMak Parameter was one that went in a straight line from 8.00 to 8.24. These values will be converted by the Tuning Scale to Frequencies. The Tuning scale is in fact a Scale To Frequency Converter.

![JMaskTT](https://user-images.githubusercontent.com/6670911/223717289-ce2b5e28-0df0-45a9-bd17-2f09ebd76d74.png)

And, when i check the generated data without this conversion to Frequencies, i get to see:

![values](https://user-images.githubusercontent.com/6670911/223721183-b2c70bd1-509e-4796-871f-956c84d12340.png)


The values are going from 8.00 to 8.24...all is well. So i expected to see, after Frequenciy Conversion, the values to go from 261 to 523.

![AllValues](https://user-images.githubusercontent.com/6670911/223722957-5d86014c-2710-4dc1-b19d-0e9080835d9e.png)

No such thing! What is that strange value of 277 at the end of the row doing there? It looks misplaced! 8.1 and 8.2 are coverted incorrectly it seems. Why does this happen? I did draw a straight line did i not??

Lets check what happens, this time not with the JMaskObject, but with nGen. In nGen i move the values over the entire Object from 8.00 to 8.24 with precision 2. Precision 2 means a resolution of 0.01. And in the next pfield i do the same but with the Tuning Scale 24-in-an-octave.

![nGenMoves](https://user-images.githubusercontent.com/6670911/223726156-fec45ca6-f5cb-4a64-9a84-e155db2e2da6.png)

I hit the TEST button and get (of course) the result:

![ScorenGen2](https://user-images.githubusercontent.com/6670911/223726527-d6cf722a-f47d-4924-b552-b9e02481cfbe.png)

This is the result i was looking for. Why does nGen do what i want and what is the difference between JMasK en nGen in this regard? Why does JMask think that 8.01 and 8.1 are one and the same?

EXPLANAITION: 


2. <INSTR_ID>: useful to determine the instr number when using more than one of the same instr.

