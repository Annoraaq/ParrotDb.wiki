# Feather file format

The feather file format is a text file format designed for ParrotDb.

## Structure

### Encoding
The character encoding is utf8.

### Class files

### Object files
The objects and attributes are stored along with their length (amount of characters). Thus, one can parse the file efficiently, even though there is a bit of memory overhead. The syntax of an object is as follows:

[id,length,length:'attr-name':'attr-value',length:'attr-name':'attr-value',...]
