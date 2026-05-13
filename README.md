# pat2-subtask2

#include <iostream>
using namespace std;

int main()
{
    char letters[26] = {
        'A','B','C','D','E','F','G','H','I','J','K','L','M',
        'N','O','P','Q','R','S','T','U','V','W','X','Y','Z'
    };

    string codes[26] = {
        ".-","-...","-.-.","-..",".","..-.","--.","....","..",".---",
        "-.-",".-..","--","-.","---",".--.","--.-",".-.","...","-",
        "..-","...-",".--","-..-","-.--","--.."
    };
    string message, fullMorse = "";

    cout << "Enter a message in English (A-Z characters only): ";
    getline(cin, message);

    cout << endl;

    for (int i = 0; message[i] != '\0'; i++)
    {
        char ch = message[i];

