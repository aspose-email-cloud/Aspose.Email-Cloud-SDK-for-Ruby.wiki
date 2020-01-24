There are 2 ways to operate with Eml/VCard/iCalendar files available in Aspose.Email Cloud.
### Property sets
First is operating files as property sets. For example, to create iCalendar file using property set ([create_calendar](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#create_calendar)):

```ruby
fileName = SecureRandom.uuid().to_s() + '.ics'
startDate = startDate.nil? ? DateTime.now + 1 : startDate
endDate = startDate + 1
@api.create_calendar(CreateCalendarRequestData.new(fileName, HierarchicalObjectRequest.new(
    HierarchicalObject.new('CALENDAR', nil, [
        PrimitiveObject.new('LOCATION', nil, 'location'),
        PrimitiveObject.new('STARTDATE', nil, startDate.strftime('%Y-%m-%d %H:%M:%SZ')),
        PrimitiveObject.new('ENDDATE', nil, endDate.strftime('%Y-%m-%d %H:%M:%SZ')),
        HierarchicalObject.new('ORGANIZER', nil, [
            PrimitiveObject.new('ADDRESS', nil, 'address@am.ru'),
            PrimitiveObject.new('DISPLAYNAME', nil, 'Piu Man')
        ]),
        HierarchicalObject.new('ATTENDEES', nil, [
            IndexedHierarchicalObject.new('ATTENDEE', nil, 0, [
                PrimitiveObject.new('ADDRESS', nil, 'attendee@am.ru'),
                PrimitiveObject.new('DISPLAYNAME', nil, 'Attendee Name')
            ])
        ])
    ]),
    StorageFolderLocation.new(@storage, @folder))))
```
### Model API
And second way is **Model API**, where files are represented using models.

#### Operate iCalendar using Model API
iCalendar Model API supports:
- Get iCalendar file from Storage as CalendarDto ([get_calendar_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_calendar_model))
- Save CalendarDto to file on Storage ([save_calendar_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#save_calendar_model))
- Get list of iCalendar files from Storage folder ([get_calendar_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_calendar_model_list))
- Get iCalendar file from Storage as AlternateView ([get_calendar_model_as_alternate](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_calendar_model_as_alternate))
- Convert CalendarDto to AlternateView ([convert_calendar_model_to_alternate](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#convert_calendar_model_to_alternate))

See examples below:
First, we can create [**CalendarDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/CalendarDto.md) object:

```ruby
calendar = CalendarDto.new
calendar.attendees = [MailAddress.new('Attendee Name', 'attendee@aspose.com', 'Accepted')]
calendar.description = 'Some description'
calendar.summary = 'Some summary'
calendar.organizer = MailAddress.new('Organizer Name', 'organizer@aspose.com', 'Accepted')
calendar.start_date = DateTime.now + 1
calendar.end_date = DateTime.now + 2
calendar.location = 'Some location'
```
This model could be saved as an .ics file:
```ruby
folder_location = StorageFolderLocation.new(@storage, @folder)
calendar_file = SecureRandom.uuid.to_s + '.ics'
@api.save_calendar_model(
    SaveCalendarModelRequestData.new(
        calendar_file,
        StorageModelRqOfCalendarDto.new(calendar, folder_location)))
```
Or converted to an [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/AlternateView.md):
```ruby
alternate = @api.convert_calendar_model_to_alternate(
    ConvertCalendarModelToAlternateRequestData.new(
        CalendarDtoAlternateRq.new(calendar, 'Create')))
```
This AlternateView can be added to [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailDto.md) object, which is also a part of Model API:
#### Operate Email using Model API
Email Model API supports:
- Get email document (EML/MHT/MSG/HTML) from storage as EmailDto ([get_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_email_model))
- Save EmailDto to file on storage, using one of supported formats ([save_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#save_email_model))
- Get list of email documents from Storage folder ([get_email_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_email_model_list))
- Send email using built-in client ([send_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#send_email_model))
- Add an email to specified folder in email account ([append_email_model_message](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#append_email_model_message))
- Fetch message from email account ([fetch_email_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#fetch_email_model))
- Get messages from email account folder ([list_email_models](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#list_email_models))

Create [**EmailDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailDto.md) object with [**AlternateView**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/AlternateView.md) from previous example:
```ruby
email = EmailDto.new()
email.alternate_views = [alternate]
email.from = MailAddress.new('From Name', 'organizer@aspose.com')
email.to = [MailAddress.new('To Name', 'attendee@aspose.com')]
email.subject = 'Some subject'
email.body = 'Some body'
```
The email variable now represents an email message with iCalendar in it. This email can be saved to an .eml file:
```ruby
email_file = "#{SecureRandom.uuid.to_s}.eml"
@api.save_email_model(
    SaveEmailModelRequestData.new(
        'Eml', email_file,
        StorageModelRqOfEmailDto.new(
            email, folder_location)))
```
Also, the email can be sent to `attendee@aspose.com` using built-in email client:
```ruby
# First, if there is no email client account configuration on storage:
# Create an IMAP account
imap_file = "#{SecureRandom.uuid.to_s}.account"
@api.save_mail_account(
    SaveMailAccountRequestData.new(
        SaveEmailAccountRequest.new(
            "imap.aspose.com", 993, "organizer@aspose.com", "Auto", "IMAP", "IMAP account",
            StorageFileLocation.new(@storage, @folder, imap_file), "OrganizerPassword")))
# Create a SMTP account
smtp_file = "#{SecureRandom.uuid.to_s}.account"
@api.save_mail_account(
    SaveMailAccountRequestData.new(
        SaveEmailAccountRequest.new(
            "smtp.aspose.com", 465, "organizer@aspose.com", "Auto", "SMTP", "SMTP account",
            StorageFileLocation.new(@storage, @folder, smtp_file), "OrganizerPassword")))

# Then, send the email
@api.send_email_model(
    SendEmailModelRequestData.new(
        SendEmailModelRq.new(imap_file, smtp_file, folder_location,email)))
```

#### Operate VCard using Model API
VCard Model API supports:
- Get VCard file from storage as [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/ContactDto.md) ([get_contact_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_contact_model))
- Save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/ContactDto.md) to Storage ([save_contact_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#save_contact_model))
- Get list of VCard files from Storage folder ([get_contact_model_list](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#get_contact_model_list))
- Recognize VCard from image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/ContactDto.md) ([ai_bcr_parse_model](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_bcr_parse_model))

Create [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/ContactDto.md):
```ruby
contact = ContactDto.new()
contact.surname = 'Thomas'
contact.given_name = 'Alex'
contact.email_addresses = [EmailAddress.new(
    EnumWithCustomOfEmailAddressCategory.new('Work'),
    'Alex Thomas', true, nil, 'alex.thomas@work.com')]
contact.phone_numbers = [PhoneNumber.new(
    EnumWithCustomOfPhoneNumberCategory.new('Work'),
    '+49211424721', true)]
contact.gender = 'Male'
```
Here `EnumWithCustom` is an enumeration with the custom value support. It has 2 fields: `value` and `description`. `description` field is used only if `value` is `"Custom"`. For example, if you want to create a phone number with the category `"For friends"`:

```ruby
number.category = EnumWithCustomOfPhoneNumberCategory.new('Custom', 'For friends')
```

To save [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/ContactDto.md) to the storage:

```ruby
contact_file = "#{SecureRandom.uuid.to_s}.vcf"
@api.save_contact_model(
    SaveContactModelRequestData.new(
        'VCard', contact_file,
        StorageModelRqOfContactDto.new(
            contact,
            StorageFolderLocation.new(@storage, @folder))))
```

To parse an image to [**ContactDto**](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/ContactDto.md):
```ruby
image = File.open('image/on/disk', 'rb') do |f|
    bin = f.read
    Base64.encode64(bin)
end
result = @api.ai_bcr_parse_model(AiBcrParseModelRequestData.new(
    AiBcrBase64Rq.new(nil, [AiBcrBase64Image.new(true, image)])))
first_vcard = result.value[0]
puts first_vcard.display_name
```