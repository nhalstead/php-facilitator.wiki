## What are events?
Events are the Objects contain all of the information to get the payload, the url, headers and all of the other related information to send a request to the URL using curl. An event will have to have the basic methods found in the `EventImp` interface to complete a request, As you have to have those methods you can make your life easy by extending the `Event` class to do most of the hard work and add some extra methods to your own custom Event.

## Making your own Event
To make your own event with ease and simplicity as well as following the other built-in events, Make a new class the `extends Event` and `implements EventImp` then you are done. If you wish to have a Base Payload (the default values set for `$this->payload`) then create a new construct function calling the parent construct function as seen below. Keep in mind that most of the time you are passing a full url to the class BUT if you want to get creative and make it so you just pass a key and it will formulate the URL you can do that as well in the constructor function as you will see below in example 2.

Now that you have your own Event you can add extra parts to it such as a custom function to toggle values such as Text to Speech.

### Example 1
```php
<?php

use nhalstead\Facilitator\Request\Event;
use nhalstead\Facilitator\Interfaces\EventInterface;

/**
 * Custom Event
 *
 */
class CustomEvent extends Event implements EventInterface {

  /**
   * Default Payload
   */
  public $payloadBase = [
    "username" => null, // Default Username value in the Payload that will be sent.
    "content" => "", // String Data
    "tts" => false // Text To Speech
  ];

  /**
   * Call Parent with the Basic Payload Layout.
   */
  public function __construct(string $url){
    parent::__construct($url, $this->payloadBase);
  }

  /**
   * Toggle the Value for the Text to Speech
   *
   * @return CustomEvent Returns Instance of Self.
   */
  public function tts_toggle(){
    $this->payload['tts'] = !$this->payload['tts'];
    return $this;
  }

  /**
   * Set the Message Content
   *
   * @param String The Message Content
   * @return CustomEvent Returns Instance of Self.
   */
  public function message(string $message = null){
    $this->payload['content'] = $message;
    return $this;
  }
}

?>
```

### Example 2
```php
<?php

use nhalstead\Facilitator\Request\Event;
use nhalstead\Facilitator\Interfaces\EventInterface;

/**
 * Custom Event
 *
 */
class CustomEventTwo extends Event implements EventInterface {

  /**
   * Default Payload
   */
  public $payloadBase = [
    "username" => null, // Default Username value in the Payload that will be sent.
    "content" => "", // String Data
    "tts" => false // Text To Speech
  ];

  /**
   * Call Parent with the Basic Payload Layout.
   */
  public function __construct(string $key){
    $url = "https://gittesting.requestcatcher.com/webhooks/publish/" . $key;
    parent::__construct($url, $this->payloadBase);
  }

  /**
   * Toggle the Value for the Text to Speech
   *
   * @return CustomEventTwo Returns Instance of Self.
   */
  public function tts_toggle(){
    $this->payload['tts'] = !$this->payload['tts'];
    return $this;
  }

  /**
   * Set the Message Content
   *
   * @param String The Message Content
   * @return CustomEventTwo Returns Instance of Self.
   */
  public function message(string $message = null){
    $this->payload['content'] = $message;
    return $this;
  }
}

?>
```

New Event in use:
```php
<?php

require_once("CustomEvent.php"); // Load the Custom Event

use nhalstead\Facilitator\Facilitator;

$e = new CustomEvent("https://gittesting.requestcatcher.com/webhooks/publish/myS3cr3tc0d3");
$e->message("Message")->tts_toggle();
WebhookCoordinator::sendStat($e);

?>
```