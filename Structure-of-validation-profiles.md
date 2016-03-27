# Structute of validation profiles

Validation profiles define a set of requirememnts, or rules in a formal syntax based on the generic veraPDF validation model. 

The syntax of rules is based on the PDF model consisting of object-oriented hierarchy of object types to be validated. Each object type contains a predefined inheritable set of simple properties as well as named links to lists of objects of other types. The complete description of the PDF model is located in [GitHub veraPDF-model repository](https://github.com/veraPDF/veraPDF-model/java).

For example, here is the definition of the `CosArray` type, representing Array objects in PDF documents:

<pre>
% PDF Array type	
type CosArray extends CosObject {
	% number of elements in the array
	property size: Integer;
	% all objects contained in the array
	link elements: CosObject*;
}
</pre>

A validation profile that lists all requirements for each object type, or validation rules in formal terminology. Each rule is a certain Boolean expression built from the object properties, elementary arithmetic, and Boolean operations. The complete set of all rules forming PDF/A validation profiles in located in [GitHub veraPDF-validation-profiles repository](https://github.com/veraPDF/veraPDF-pdfbox-validation).


Each of the rules is based on a certain "shall" requirement from one of the PDF/A specifications. In addition, we often refer to the relevant PDF specifications for extra details. For example, one of the requirements of PDF/A-1 standard is that any array shall contain at most 8191 elements. This is reflected as a Rule 6.1.12-5 in PDF/A-1b and PDF/A-1a validation profiles. It is formalized as a boolean test condition:

`size <= 8191`

that has to be satisfied for all objects of type `CosArray` found in the PDF document.