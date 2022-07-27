# Form Field File Uploader
A form field designed to support the uploading of files. Performs client-side and server-side validation of those files on submit.

## Additional Arguments
### max_size
Maximum size in bytes allowed for individual files. Note that php.ini upload_max_filesize will override if it is smaller. May have issues when all files together exceed size of php.ini post_max_size.

### mime_type
Accepts only a .json array of strings representing allowed file/mime types for client-side and server-side validation. File extensions are _not_ supported. See [common mime types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types).

### Example

```
{
        "type":"FileUploader",
        "label":"Resume",
        "name":"resume",
        "id":"resume",
        "max_size":2000000,
        "mime_type": [
            "application/msword",
            "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
            "application/pdf",
            "image/jpg",
            "image/png",
            "text/plain"
        ],
        "multiple":false,
        "required":false
}
```

## Processing Files After Upload
File field class does no file handling automatically. The php function below is somewhere to start, however.

### File Handling Example

```
// Moves files uploaded from a form input with name="$input_name" to $move_to directory.
// Returns: An object with properties of:
//      $success = true/false, based on successful move of all files and
//      $files = [], an array containing complete filepath of each file successfully moved.
function moveUploadedFilesTo($input_name, $move_to) {

    $num_files = count($_FILES[$input_name]['name']);
    $success_log = [];
    $files = [];
    for ($i = 0; $i < $num_files; $i++) {

        $file_name = basename($_FILES[$input_name]['name'][$i]);
        $new_filepath = $move_to . "/" . $file_name;

        $success = move_uploaded_file($_FILES[$input_name]['tmp_name'][$i], $new_filepath);
        array_push($success_log, $success);
        if($success) {
            array_push($files, $new_filepath);
        }
    }
    $return_object = new stdClass();
    $return_object->success = !in_array(false, $success_log);
    $return_object->files = $files;
    return $return_object;
}
```

