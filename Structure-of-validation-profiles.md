# Structute of validation profiles

Validation profiles define a set of requirememnts, or rules in a formal syntax based on the generic veraPDF validation model. 

The syntax of rules is based on the PDF model consisting of object-oriented hierarchy of object types to be validated. Each object type contains a predefined inheritable set of simple properties as well as named links to lists of objects of other types. The complete description of the PDF model is located in [GitHub veraPDF-model repository](https://github.com/veraPDF/veraPDF-model/java).

For example, here is the definition of the `CosString` type, representing String objects in PDF documents:

<pre>
% PDF String type
type CosString extends CosObject {
	% internal byte presentation of the string after decoding from hex format 
	% (for strings in hexadecimal format) or after decoding all escape sequences (for strings in standard format)
	property value: String;
	% true if the string is stored in Hex format
	property isHex: Boolean;
	% true if the all non-white-space characters if the hexadecimal 
	% string belong to the range 0-9, a-f, A-F
	property containsOnlyHex: Boolean;
	% for hexadecimal strings the number of Hex digits 
	% (non-white-space characters in the range 0-9, a-f, A-F); 0 for strings in standard format
	property hexCount: Integer;
}
</pre>

A validation profile that lists all requirements for each object type, or validation rules in formal terminology. Each rule is a certain Boolean expression built from the object properties, elementary arithmetic, and Boolean operations.

Each of the rules is based on a certain "shall" requirement from one of the PDF/A specifications. In addition, we often refer to the relevant PDF specifications for extra details.