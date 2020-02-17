This is an automated email configuration discovery API. It performs more than 5 different configuration discovery methods simultaneously to support the maximum count of email providers.
You can find an email server's configuration with these 3 different methods:
### Discover without validation
The simplest way to discover email configuration is calling [discover_email_config](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#discover_email_config) method:
```ruby
configs = @api.discover_email_config(
    DiscoverEmailConfigRequestData.new('example@gmail.com'))
```
This method performs email configuration discovery using all methods that do not require validation. All methods invoked in parallel and the best result is returned to the user.
`DiscoverEmailConfigRequest` contains one extra field - `fast_processing`. This field determines that there is no need for the best possible result. If `fast_processing` is set to `true`, service will also run all discover methods in parallel and return the first successful result without waiting for others:
```ruby
configs = @api.discover_email_config(
    DiscoverEmailConfigRequestData.new('example@gmail.com', true))
```
`discover_email_config` returns list of `EmailAccountConfig` objects. Use reference documentation to see list of available configuration fields: [EmailAccountConfig reference](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailAccountConfig.md)
`extra_info` field contains extra information like OWA or EWS urls, enable protocol instructions, etc.
For example, to print IMAP configuration for Gmail to console:
```ruby
imap = configs.value.find { |item| item.protocol_type == 'IMAP' }
puts imap
```
This code will print text like:
```
{
    :displayName=>"gmail.com",
    :protocolType=>"IMAP",
    :host=>"imap.gmail.com",
    :port=>993,
    :socketType=>"SSLAuto",
    :authenticationTypes=>[],
    :extraInfo=>[],
    :isValidated=>false
}
```

### Discover with validation
To discover email configuration with validation, use methods [discover_email_config_oauth](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#discover_email_config_oauth) and [discover_email_config_password](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#discover_email_config_password).
These methods use all algorithms from `DiscoverEmailConfig` and some extra. Also, the discovered configuration will be validated, if it is possible. Service will try to connect to all discovered protocols using provided auth data.
#### Discover using password
To discover email configuration using password authentication use [discover_email_config_password](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#discover_email_config_password) method:
```ruby
configs = @api.discover_email_config_password(
    DiscoverEmailConfigPasswordRequestData.new(
        DiscoverEmailConfigPassword.new(
            'example@gmail.com', true, nil, 'example.password')))
```
You can also provide `login`, if it is not same as `address`.
#### Discover using OAuth 2.0
To discover email configuration using OAuth 2.0 use [discover_email_config_oauth](https://github.com/aspose-email-cloud/aspose-email-cloud-ruby/blob/master/docs/EmailApi.md#discover_email_config_oauth) method:
```ruby
configs = @api.discover_email_config_oauth(
    DiscoverEmailConfigOauthRequestData.new(
        DiscoverEmailConfigOauth.new(
            'example@gmail.com', true, nil, 'client id',
            'client secret', 'refresh token')))
```
You can provide `login` if it is not same as `address`. You can also provide `request_url` (an URL to obtain an access token). For some servers `request_url` is discovered automatically.