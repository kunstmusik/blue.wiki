_Author: Menno Knevel_

This article is a collection of things that i encounter when working in Blue, and - although maybe being perfectly logical in itself - strike me as being 'odd' or 'non-intuitive'.

1. ISSUE: working to generate Scores with JMask, and wanting to scale the generated values with the Tuning Scale in the Note Processor. The created Tuning Scale  is one where an octave is divided in 24 slices. This still allows to see the notes relative to one another, like the PianoRoll and any other DAW showing a Midi layout of 12-notes-in-an-octave. Only this time 2 times the resolution...

![Properties24Scale](https://user-images.githubusercontent.com/6670911/223716852-9731ed78-9cb8-4b53-b718-4e204149f857.png)

The basic axis = 261.625565. This is an important value as you will see later in this story!


The JMak Parameter was one that went in a straight line from 8.00 to 8.24. These values will be converted by the Tuning Scale to Frequencies. The Tuning scale is in fact a Scale To Frequency Converter.

![JMaskTT](https://user-images.githubusercontent.com/6670911/223717289-ce2b5e28-0df0-45a9-bd17-2f09ebd76d74.png)

And, when i check the generated data without this conversion to Frequencies, i get to see:

![values](https://user-images.githubusercontent.com/6670911/223721183-b2c70bd1-509e-4796-871f-956c84d12340.png)


The values are going from 8.00 to 8.24...all is well. So i expected to see, after Frequenciy Conversion, the values to go from 261 to 523.

![AllValues](https://user-images.githubusercontent.com/6670911/223722957-5d86014c-2710-4dc1-b19d-0e9080835d9e.png)

No such thing! What is that strange value of 277 at the end of the row doing there? It looks misplaced! 8.1 and 8.2 are coverted incorrectly it seems.

- Blue PCH: works in PianoRoll but not in JMask. Tuning Note Processor and different scales.
- <INSTR_ID>: useful to determine the instr number when using more than one of the same instr.

