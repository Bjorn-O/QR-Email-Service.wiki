# Explanation

This page is to instruct the developer on how to create a Mailto QR-Code. Please follow these steps diligently.

## QR-Codes

QR-Codes are visual representation of a single string of data that acts as a command for a computer to execute, in this case we use the mailto command. Since it's a command, make sure to follow the syntax precisely and not to use spaces.

## Mailto

A universal command that will open the device's preferred mailing application and set up a new E-Mail to the specified address. Depending on the command, this E-Mail can also have a pre-set Subject and Body

### Syntax

When making a Mailto command, please follow these following syntax rules;
* You begin the command with `mailto:Example@Exampledomain.tld`
* For the first command in the string you must introduce it with a question mark. (`?`)
  * For each subsequent parameter you must introduce it with an ampersand. (`&`)
* If you want to add a CC parameter, you add `cc=secondEmail@exampledomain.tld`to the end of your mailto command
  * FE: `mailto:example@exampledomain.tld?cc=secondEmail@exampledomain.tld`
  * This also works with bcc
* To define the subject parameter, you add `subject=Hello`
  * If you'd like to add a space in your subject, beware of URL/Percent-Encoding. If you want your subject to be Hello World!, you would need to do as follows: `mailto:Example@Exampledomain.tld?subject=Hello%20World!`

* To define the body parameter, you add `body=Hello`
  * The body follows the same ruling as the subject, and must be paid attention to. To define new lines in Percent encoding, please use %0A or %0D or %0D%0A