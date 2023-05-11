# Here are some nifty definitions from the bash manual

* builtin
> A command that is implemented internally by the shell itself, rather than by an executable program somewhere in the file system. 

* control operator
> A token that performs a control function. It is a newline or one of the following: ‘||’, ‘&&’, ‘&’, ‘;’, ‘;;’, ‘;&’, ‘;;&’, ‘|’, ‘|&’, ‘(’, or ‘)’. 

* metacharacter
> A character that, when unquoted, separates words. A metacharacter is a space, tab, newline, or one of the following characters: ‘|’, ‘&’, ‘;’, ‘(’, ‘)’, ‘<’, or ‘>’. 

* operator
> A control operator or a redirection operator. See [Redirections](https://www.gnu.org/savannah-checkouts/gnu/bash/manual/bash.html#Redirections), for a list of redirection operators. Operators contain at least one unquoted metacharacter.

* token
> A sequence of characters considered a single unit by the shell. It is either a word or an operator.

* word
> A sequence of characters treated as a unit by the shell. Words may not include unquoted metacharacters. 