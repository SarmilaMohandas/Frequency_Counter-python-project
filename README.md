# Frequency_Counter-python-project
Print(“ FREQUENCY COUNTER USING DICTIONARY “)
Text = input(“Enter a sentence: “)
Char_freq = {}
Word_freq = {}
Vowels = “aeiouAEIOU”
Vowel_count = 0
Consonant_count = 0
Digit_count = 0
Space_count = 0
Special_count = 0
Uppercase_count = 0
Lowercase_count = 0

For ch in text:
    If ch in char_freq:
        Char_freq[ch] += 1
    Else:
        Char_freq[ch] = 1
    If ch in vowels:
        Vowel_count += 1
    Elif ch.isalpha():
        Consonant_count += 1
    If ch.isdigit():
        Digit_count += 1
    If ch == “ “:
        Space_count += 1
    If ch.isupper():
        Uppercase_count += 1
    If ch.islower():
        Lowercase_count += 1
    If not ch.isalnum() and ch != “ “:
        Special_count += 1
Words = text.split()
For word in words:
    Word = word.lower()
    If word in word_freq:
        Word_freq[word] += 1
    Else:
        Word_freq[word] = 1

Print(“\n========== CHARACTER FREQUENCY ==========”)
For key in char_freq:
    Print(“’” + key + “’” + “ : “, char_freq[key])
Print(“\n========== WORD FREQUENCY ==========”)
For key in word_freq:
    Print(key, “:”, word_freq[key])
Print(“\n========== STATISTICS ==========”)
Print(“Total Characters      :”, len(text))
Print(“Unique Characters     :”, len(char_freq))
Print(“Total Words           :”, len(words))
Print(“Unique Words          :”, len(word_freq))
Print(“Vowels                :”, vowel_count)
Print(“Consonants            :”, consonant_count)
Print(“Digits                :”, digit_count)
Print(“Spaces                :”, space_count)
Print(“Uppercase Letters     :”, uppercase_count)
Print(“Lowercase Letters     :”, lowercase_count)
Print(“Special Characters    :”, special_count)
Max_char = “”
Max_count = 0
For key in char_freq:
    If char_freq[key] > max_count:
        Max_count = char_freq[key]
        Max_char = key
Print(“\nMost Frequent Character :”, max_char)
Print(“Frequency               :”, max_count)
Max_word = “”
Max_word_count = 0

For key in word_freq:
    If word_freq[key] > max_word_count:
        Max_word_count = word_freq[key]
        Max_word = key
If len(words) > 0:
    Print(“Most Frequent Word      :”, max_word)
    Print(“Frequency               :”, max_word_count)
Clean_text = text.replace(“ “, “”).lower()
If clean_text == clean_text[::-1]:
    Print(“\nPalindrome Status       : Yes”)
Else:
    Print(“\nPalindrome Status       : No”)
Print(“Reversed String         :”, text[::-1])
Print(“\nProgram Completed Successfully”)
