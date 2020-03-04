# Requirements for the compressor in Assembly MIPS:

1. Have as input the name of a text file (.txt);
2. Compress data from the input file using the method LZ78, for that it will be needed:
        1. Create a dictionary for the sequences of characteres seen along the text; 
        2. Use a buffer where will be concatenated the read characteres; 
	3. Compare the buffer strings with the ones in the dictionary;
	4. Substitute the strings in the input for the ones created in the dictionary that represent said sequence;
3. Output the created dictionary in a separate file;
4. Output the result file in a compressed file (.lzw).

# Requirementes for the decompressor in Assembly MIPS:
 
1. Have as input the name of a compressed file (.lzw);
2. Read the name of the dictionary file from the user, constituting another input;
3. Decompress the file using the dictionary and output the result in a uncompressed text file.