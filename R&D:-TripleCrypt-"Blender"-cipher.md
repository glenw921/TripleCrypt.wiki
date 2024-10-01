Create a JavaScript function library, to be named TCBlender.js, with these utilities:
1. Cipher()
   - INPUT: Plain Text to be ciphered.
   - OUTPUT: Ciphered Text and Cipher Key (a code that captures the sequence of cipher actions taken such that the actions can be reversed in order). 
   - This function applies multiple sequences of scrambling, substitution, and compression, to remove the ability to combat deciphering techniques, such as frequency analysis.
   - Hi frequency characters will have multiple substitutions to reduce their frequency.
   - Low frequency characters will be hidden by a matching number of randomly placed chaff characters.
   - Scrambling can be performed using a random sequence of character swaps (divide the data into segments of length X, reverse the character sequence in the segment. Repeat a random number of times.
   - Run the text through a compression algorithm.
   - Conduct the various scrambling actions a random number of times and in a random sequence, but doing each some minimum number. Record the sequence of operations so that it can all be reversed by Decipher().
   - ERROR HANDLING: Fails noisily so that encryption is halted. It is essential, above all else, that a user's data be recoverable if encrypted.
2. Decipher()
   - INPUT: Cipher Text to be deciphered and Cipher Key (see Cipher() OUTPUT).
   - OUTPUT: Plain Text.
   - This function will perform reverse order cipher actions, as recorded in the Cipher Key, on Cipher Text such that Plain Text is eventually produced.
   - ERROR HANDLING: Any failure should be accompanied be useful information and instructions to that user is maximally empowered to decrypt their data.

NOTE: The purpose of this cipher system is to enhance the strength of more standard encryption methods by obfuscating their outputs. It should be applied before/between/after performing other encryptions so that attackers will have difficulty determining if their attack has been successful.