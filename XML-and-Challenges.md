Wiki markdown is a line oriented content element definition. The first character of a line defines e.g. if it is an enumeration or an bullet list (`itemize` in LaTeX)
```markdown
this is a line 1 of a TextBlock 
* this is a line 1 of a BulletList
* this is a line 2 of a BulletList
this is a line 1 of the next TextBlock
this is a line 2 of the next TextBlock with inline math <math>k^2</math>
# this is a line 1 of a EnumList
# this is a line 2 of a EnumList
the following lines define a MathBlock as separate rendered line
:<math>
  \sum_{k=1}^{n} k^2
  + n^3  
</math> 
the next to lines of the document are indented (text block shifted right). 
: this is a line 1 of an Indentation
: this is a line 2 of an Indentation
Considering the next mathematical expression of an arithmetic task
to devide 12 by 4, which is equal to 3 as inline math 
will be defined as <math>12 : 4 = 3</math>. Inside the MathInline we can 
have new lines that corrupt the line oriented parsing. With <math>12
: 4 = 3 </math> and without tokenize the math expression this line is 
interpreted as an indentation.
```
