Aspose.Email Cloud supports different Email message file formats:
- EML
- MSG
- MHTML
- HTML

Email message file can be downloaded from the Storage in any of these formats (use [get_email_as_file](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_email_as_file)):
```ruby
email_file = api.get_email_as_file(
    GetEmailAsFileRequestData.new(
        'file.eml', #File name on the Storage
        'Msg',  #desired format
        'First Storage',    #The Storage name
        'folder/on/storage' #File location on the Storage
    ))
converted = File.open(email_file, 'rb') do |f|
    bin = f.read
    # ...
end
```

To convert an email message file from disk to desired format, use [convert_email](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#convert_email):
```ruby
email_file = api.convert_email(
    ConvertEmailRequestData.new('Msg', File.new('file/on/disk')))
converted = File.open(email_file, 'rb') do |f|
    bin = f.read
    # ...
end
```