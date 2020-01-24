Name API supports:
- Person's gender detection ([ai_name_genderize](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_genderize))
- Format name ([ai_name_format](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_format))
- Compare names ([ai_name_match](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_match))
- Expand name into list of possible alternatives ([ai_name_expand](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_expand))
- Complete name ([ai_name_complete](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_complete))
- Parse out a person's name from an email address ([ai_name_parse_email_address](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_parse_email_address))
- Parse name to components ([ai_name_parse](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#ai_name_parse))

See examples below:
- Detect a person's gender by name
```ruby
result = api.ai_name_genderize(
    AiNameGenderizeRequestData.new('John Cane'))
# the result contains a list of hypothesis about a person's gender.
# all hypothesis include score, so you can use the most scored version,
# which will be the first in a list:
puts result.value[0].gender # prints 'Male'
```
- Format person's name using defined format
```ruby
result = api.ai_name_format(
    AiNameFormatRequestData.new('Mr. John Michael Cane', nil, nil, nil, nil, '%t%L%f%m'))
puts result.name # prints 'Mr. Cane J. M.'
```
- Compare the names to find out if they belong to the same person or not
```ruby
first = 'John Michael Cane'
second = 'Cane J.'
result = api.ai_name_match(
    AiNameMatchRequestData.new(first, second))
puts result.similarity >= 0.5 # prints 'true', names look similar
```
- Expand a person's name into a list of possible alternatives
```ruby
name = 'Smith Bobby'
result = api.ai_name_expand(AiNameExpandRequestData.new(name))
result.names
    .each {|weighted|puts weighted.name} # prints 'Mr. Smith', 'B. Smith', etc.
```
- Get k most probable names for given starting characters

```ruby
prefix = 'Dav'
result = @api.ai_name_complete(
    AiNameCompleteRequestData.new(prefix))
names = result.names
    .map {|weighted|"#{prefix}#{weighted.name}"}
    .each {|name|puts name} # prints 'David', 'Dave', 'Davis', etc.
```
- Parse out a person's name from an email address

```ruby
address = 'john-cane@gmail.com'
result = @api.ai_name_parse_email_address(
    AiNameParseEmailAddressRequestData.new(address))
extracted_values = result.value
    .map { |item| item.name }
    .reduce(:+)
given_name = extracted_values.find {|item| item.category == 'GivenName'}
surname = extracted_values.find {|item| item.category == 'Surname'}
puts given_name.value # prints 'John'
puts surname.value # prints 'Cane'
```