The `Business` class provides two methods for saving and loading from files: `to_file()` and `from_file()`. Both of these take either a filepath or file-like object. `to_file()` also supports a "compressed" keyword argument to indicate whether the save should be compressed or not.

## Internals
The business and all of the classes it uses (`Inventory`, `Loan`, `DishMenu`, etc.) are serialized to disk as JSON objects using `to_dict()` methods and a JSONEncoder subclass. When loading with the business, a JSONDecoder subclass deserializes the object, does literal conversions such as casting to `decimal.Decimal`, and then the business's `from_dict()` method converts nested objects in the dictionary before instantiating itself with it.

The save file currently does not store version information.

### Compression
If you want the save to be compressed to reduce file size, or (as originally intended) to obfuscate the save to prevent tampering with it with a text editor, you can pass `compressed=True` keyword argument into the `to_file()` method, which dumps the JSON without indentation, encodes it in base64, and then compresses it with the zlib library. Note that the `compressed` parameter is not required when loading from the file; it will attempt both loading as plain JSON and as a compressed file.

## Interface
The `Manager` can store some of its own information on how the business should be saved, such as the save filepath and if it should be compressed. This info is used in the manager's `save_business()` and `reload_business()` methods. It however does not get included in the save, and is intended to be stored separately.