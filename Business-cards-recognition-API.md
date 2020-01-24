This is a business card scanner, which allows you to convert captured business card and name card images into a vCard format to store contacts. Convert images into VCard file.
![Business card recognition](images/bcr.jpg)
Use [ai_bcr_parse_storage](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_bcr_parse_storage) method to recognize VCard from image located on storage:
```ruby
# Upload a business card image to storage
storage = 'First Storage'
image = File.new('path/to/image')
# Supports different image formats: PNG, JPEG, BMP, TIFF, GIF, etc.
image_file_name = 'someFileName.png'
api.upload_file(
    UploadFileRequestData.new(image_file_name, image, storage))
out_folder = 'some/folder/on/storage' # Business card recognition results will be saved here
api.create_folder(CreateFolderRequestData.new(out_folder, storage))
# Call business card recognition action
result = api.ai_bcr_parse_storage(AiBcrParseStorageRequestData.new(
    AiBcrParseStorageRq.new(
        nil,
        [AiBcrImageStorageFile.new(true, StorageFileLocation.new(storage, '', fileName))],
        StorageFolderLocation.new(storage, out_folder))))
# Get file name from a recognition result
# result.value can contain multiple files,
# if we sent multicard images or multiple images
contact_file = result.value[0]
# You can download the VCard file, which produced by the recognition method
downloaded = api.download_file(DownloadFileRequestData.new(
    "#{contact_file.folder_path}/#{contact_file.file_name}", contact_file.storage))
# Let's print file contents:
content = IO.read(downloaded)
puts content
# Also, you can get VCard object properties’ list using Contact API
contact_properties = api.get_contact_properties(
    GetContactPropertiesRequestData.new(
        'vcard',
        contact_file.file_name,
        contact_file.folder_path,
        contact_file.storage))
# All VCard’s properties are available as a list.
# Complex properties are represented as hierarchical structures.
# Let's print all primitive properties’ values:
contact_properties.internal_properties
    .filter {|property| property.type == 'PrimitiveObject'}
    .each {|property| puts "Property name:#{property.name}, value:#{property.value}"}
```

If image is not located on storage yet, it can be converted to Base64 and parsed using [ai_bcr_parse](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_bcr_parse) method:
```ruby
# Read image from file and convert it to Base64 string
image = File.open('path/to/image', 'rb') { |f|
    bin = f.read
    Base64.encode64(bin)
}
result = api.ai_bcr_parse(AiBcrParseRequestData.new(
    AiBcrBase64Rq.new(nil, [AiBcrBase64Image.new(true, image)])))
# Result contains all recognized VCard objects (only the one in our case)
contact_properties = result.value[0]
# VCard object is available as a list of properties, without any external calls:
contact_properties.internal_properties
    .filter {|property| property.type == 'PrimitiveObject'}
    .each {|property| puts "Property name:#{property.name}, value:#{property.value}"}
```