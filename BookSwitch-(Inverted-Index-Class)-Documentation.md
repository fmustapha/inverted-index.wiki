<a name="InvertedIndex"></a>

## InvertedIndex
**Kind**: global class  

* [InvertedIndex](#InvertedIndex)
    * _instance_
        * [.readFile(eachFile)](#InvertedIndex+readFile) ⇒ <code>Object</code>
        * [.createIndex(book, filename)](#InvertedIndex+createIndex)
        * [.getIndex(filename)](#InvertedIndex+getIndex)
        * [.searchIndex(searchWords, searchBook)](#InvertedIndex+searchIndex)
    * _static_
        * [.InvertedIndex](#InvertedIndex.InvertedIndex)
            * [new InvertedIndex()](#new_InvertedIndex.InvertedIndex_new)
        * [.validateFile(jsonContent)](#InvertedIndex.validateFile)
        * [.uniqueWords(words)](#InvertedIndex.uniqueWords)
        * [.tokenizeWords(text)](#InvertedIndex.tokenizeWords)
        * [.splitAndSort(docObject)](#InvertedIndex.splitAndSort)
        * [.concatenateText(jContent)](#InvertedIndex.concatenateText)

<a name="InvertedIndex+readFile"></a>

### invertedIndex.readFile(eachFile) ⇒ <code>Object</code>
**Kind**: instance method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns**: <code>Object</code> - fileContent - content of the read file  

| Param | Type | Description |
| --- | --- | --- |
| eachFile | <code>Object</code> | Javascript object containing file properties |

<a name="InvertedIndex+createIndex"></a>

### invertedIndex.createIndex(book, filename)
**Kind**: instance method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{object}**: this.indexedFiles - contains filenames and their corresponding contents.  

| Param | Type | Description |
| --- | --- | --- |
| book | <code>Array</code> | contents of a JSON formatted file |
| filename | <code>String</code> | name of the file |

<a name="InvertedIndex+getIndex"></a>

### invertedIndex.getIndex(filename)
**Kind**: instance method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{object}**: this.indexedFiles - displays file title and indices of words in the file  

| Param | Type | Description |
| --- | --- | --- |
| filename | <code>String</code> | the name of the JSON file |

<a name="InvertedIndex+searchIndex"></a>

### invertedIndex.searchIndex(searchWords, searchBook)
**Kind**: instance method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{object}**: searchOutput - the words and corresponding indices  

| Param | Type | Description |
| --- | --- | --- |
| searchWords | <code>String</code> | the words you require indices for |
| searchBook | <code>String</code> | the name of the file |

<a name="InvertedIndex.InvertedIndex"></a>

### InvertedIndex.InvertedIndex
**Kind**: static class of <code>[InvertedIndex](#InvertedIndex)</code>  
<a name="new_InvertedIndex.InvertedIndex_new"></a>

#### new InvertedIndex()
Creates an instance of InvertedIndex.

<a name="InvertedIndex.validateFile"></a>

### InvertedIndex.validateFile(jsonContent)
**Kind**: static method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{boolean}**: isValid - returns true if a json file is valid and false otherwise  

| Param | Type |
| --- | --- |
| jsonContent | <code>Object</code> | 

<a name="InvertedIndex.uniqueWords"></a>

### InvertedIndex.uniqueWords(words)
**Kind**: static method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{array}**: item -returns an array of words without duplicates.  

| Param | Type | Description |
| --- | --- | --- |
| words | <code>Array</code> | takes in an array of words with possible duplicates. |

<a name="InvertedIndex.tokenizeWords"></a>

### InvertedIndex.tokenizeWords(text)
**Kind**: static method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{string}**: text - a string of spaced words with no unwanted characters  

| Param | Type | Description |
| --- | --- | --- |
| text | <code>String</code> | a string of spaced words with unwanted characters |

<a name="InvertedIndex.splitAndSort"></a>

### InvertedIndex.splitAndSort(docObject)
**Kind**: static method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{object}**: docObject - an object containing an array of words.  

| Param | Type | Description |
| --- | --- | --- |
| docObject | <code>Object</code> | an object containing a string of characters. |

<a name="InvertedIndex.concatenateText"></a>

### InvertedIndex.concatenateText(jContent)
**Kind**: static method of <code>[InvertedIndex](#InvertedIndex)</code>  
**Returns{object}**: concatenatedText - returns the concatenated values of object keys  

| Param | Type | Description |
| --- | --- | --- |
| jContent | <code>Object</code> | single object of a JSON formatted file |

