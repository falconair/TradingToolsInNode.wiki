---
layout: post_page
title: Writing Trading Utilities in Javascript
excerpt: We need editors for high resolution monitors
comments: true
draft: true
---

In this blog post, I will show javascript code for utilities which should be helpful to programmers who work pn professional financial trading systems. Specifically, I will write a very simple implementation of FIX protocol, used widely across the trading industry. The code I show here will be sifficient for writing support and monitoring tools but won't be fast enough to be used in latency sensitive enviornments.

As with my previous posts, my goal is to investigate concepts and technologies I don't get to use very much at work. Hopefully fellow trading system developers will save a few hours or a few days of work. Those of you who are not trading system developers should enjoy a peek into a new industry.

### Utilities, not trading systems
Let me limit the scope of problems I am attempting to tackle in this post. Most professional trading systems are written in C++, Java and C#. Many latency sensitive (aka HFT or High Freqncy Trading) companies are even moving to harware only solutions. It clearly doesn't make sense to try to shoehorn Javascript in such environments. However, while mainline systems are written in more "enterprise" languages, there are plenty of utilities which operate on financial data but don't need the expertise of FPGA developers.

Almost all of my experience is with the kinds of trading environments one might see at hedge funds or brokers. I don't have enough experience working with individual traders, aka day traders. I hope raeders understand the code shown here, written over a few nights, shouldn't be used to trade actual money (your own or your clients').

### FIX protocol
In trading environments, much of what developers do involves streaming data such as prices of assets and order information, such a bids or offers and status updates such as fills, cancels, rejections and the like. An earlier [post] (TODO) of mine describes financial exchanges from a developer's perspective and may be informative to you. Another earlier [post](TODO) describes the FIX protocol in greater detail, although I will go over the basics here again.

FIX or Financial Exchange Protocol is a text based protocol which has been in use for over 25 years<sup>[1](#footnote1)</sup>. It is a set of set of tag, value pairs seperated by a delimiter (actual delmiter is the non-printable character SOH, not '|' as shown below).

## `8=FIX.4.2|9=035|....|10=345|`

It starts with tag 8, containing the version of FIX, followed by tag 9, containing the length of the message and ends with tag 10, which contains a checksum, use to confirm the integrity of the message. Every FIX message also contains other administrative fields, such as the time a message was sent, sequence numbers to make sure gaps are identified, identification tokens of the sender and receiver and the type of message being transmitted. The remining tags contain business specific information. For example, if the message contains a new order, it will contains symbol, quantify, price and other related information. FIX defines a fairly large number of message types, although just a handful are used by most companies. Our examples will look at Login, Login response, NewOrderSingle (new order), ExecutionReport (updates on that order, such as acknoledgement of receipt, fill notification, etc.).

I'm always impressed by colleagues who can read these messages as if they were English prose. I'm not one of those people, which is why I created [this](http://fixparser.targetcompid.com) tool. Paste your FIX messages in there and it will parse it and show you the result in an easy to interpret table. Thousands of people find it useful so don't feel bad if you don't like the idea of memorizing the tags.

This post is mainly concerned with parsing standard FIX messages<sup>[2](#footnote2)</sup> to build higher level utilities. Professional trading system developers will already know what I'm describing here and newbies only need an overview so I won't go into further details about FIX message heirarchy.

### User level API
FIX is a low level protocol, which means a developer writing utilities or tools should be provided which a higher level interface. I chose to use Javascript's new Map interface. A map contains keys and values, which maps cleanly<sup>[3](#footnote3)</sup> to FIX's tags and values. For example, a user should be able to use code like this: ```message.set('symbol','GOOG')```, rather than doing text munging.

_A note about Javascript Map, I'm not sure I will continue to use it. I feel like Map and the object literal syntax cover the same territory for me. Why would I move away from built-in JSON syntax to using a Map? I'm sure pro Javascript developers have good reasons but I just ended up with a sub-optimal API._

Notice that the key in the map is 'symbol' and not whatever numeric tag represents it. As I write this, I have no idea what the correct tag number is and I will have to google the correct value. This is why there are a handful of dictionary lookups. In the code below, you will often see `fields['<string mnemonic>']` which returns the numeric tag for the mnemonic from a dictionary. Incidenally, the dictionaries also contain numeric tag to string mnemonic mappings, so `fields['35']` will return 'MsgType.' There are similar mappings for message types and enums for fields. The data for these dictionaries comes from QuickFIXEngine's [website](http://quickfixengine.org/). I believe they generated this data from more complex data files provided by the folks who manage FIX. In the repository for this [blog](TODO), I provide xsl stle sheets which convert this data to JSON files.

TODO: show complex example like fill.set(fields['ExecTransType'], enums[fields['ExecTransType']]['NEW']);

_QuickFIX is a set of FIX implementations whcih has existed since the dawn of time and provides very stable code. Many companies use their code in production. My code here should be thought of as a bunch of utilities for writing FIX code, their code is a much more complete solution, which naturally adds a bit more complexity._

So you create a message by adding values to a map. If you want to buy a 100 shares of Google, you add 'GOOG' as the symbol, 100 as quantity and perhaps some price as the limit. However, all messages contain sequence numbers, sender and target IDs, timestamps, etc. It makes no sense for you to provide these manually. This is why the FIXSession object contains state specific to every session. You can choose to send a bad sequence number, if you want to test such behavior, but the default is to fill in as much information for you as is reasonable. Similarly, managing heartbeat messages is a pain, which is why the Heartbeater object handles these for you<sup>[4](#footnote4)</sup> (as long as you enable them).

Create FIXSession and Heartbeater as follows:

```javascript
const fix_session = new FIXSession( "FIX.4.2", 'SENDER', 'TARGET');
const heartbeater = new Heartbeater(fix_session);
...
heartbeater.enable(<seconds between heartbeats>);
```

_A note about Javascript streams interface. I had a difficult time correctly using streams and while the current implementation has been tested, I still may not fully understand it. A large part of the confusion was that I kept expecting them to work like Netty's [ChannelPipeline](https://netty.io/4.0/api/io/netty/channel/ChannelPipeline.html), which uses the Intercepting [Filter pattern](https://en.wikipedia.org/wiki/Intercepting_filter_pattern). Sometime around 2011 I had my own [implementation](https://github.com/falconair/nodepipe) of this pattern in npm under the name 'pipe' (although another coder asked to take over the name). In the code I show below, you will often see that I am writing data as `heartbeater.write(..)` instead of `socket.write(...).` This is because heartbeater is _piped_ with the transport socket as `heartbeater.pipe(socket)`_

`heartbeater` just listens for outgoing messages and if a message hasn't been sent in predefined number of seconds, it sends a heartbeat. This code is annoying enough that it is coded in its own class which is added to your code via a pipe.


### TCP server and client in node
Before I go any further, here is what a simple client looks like in node (adapted from Node's docs):

```javascript
const net = require('net');
const client = net.connect({port: 8124}, () => {
  console.log('connected to server!');
  client.write('world!\r\n');
});
client.on('data', (data) => {
  console.log(data.toString());
  client.end();
});
```

The server implementation is even simpler:

```javascript
const net = require('net');
const server = net.createServer((c) => {
  console.log('client connected');
  c.on('end', () => { console.log('client disconnected'); });
  c.on('data', () => { console.log('client data:'+data); });
  c.write('hello\r\n');
}).listen(8124, () => { console.log('server bound'); });
```


### Raw string to FIX map (and back)
TCP doesn't know where one message ends and another berings. If you get a notification of a new message, it may be half a message or five and a half messages. This means that we need to extract full messages of the network buffer and leave incomplete messages in there. Some [earlier](TODO) [projects](TODO) which mine which provide a more complete implementation of FIX use a much more effecient and logically correct frame decoding logic. For the purpose of this post, I just use a simple regex to look for the beginning and the end of a message. This is what you see in the `RegexFrameDecoder` class below:

```javascript
class RegexFrameDecoder extends stream.Transform{
  constructor(regex,opt){
    super(opt);
    this.buffer = '';
    this.regex = regex;
  }

  _transform(chunk, encoding, callback){
    const chunks = (this.buffer + chunk).toString().split(this.regex);
    for(var i = 0; i < chunks.length -1; i++){ this.push(chunks[i]); }
    this.buffer = chunks[chunks.length-1];
    callback();
  }
}
```
_As I mentioend a moment ago, this code doesn't take performance into account at all. I'm also probably misuing .toString() here instead of correctly setting the encoding for streams. I also like calling this a 'frame decoder.' This is the terminology used by Netty and I don't see it being used else where._


I add this decoder to the input socket stream so by the time a user sees data, they see fully formed, individual messages:

```javascript
socket
  .pipe(new RegexFrameDecoder(/(8=.+?\x0110=\d\d\d\x01)/g))
  .on('data', (data)=>{
    const fix = data.toString();
    ...
  });
```

Code to convert this message to a map is trivial, and is included in the FIXSession class as a utility method:

```javascript
static toMap(fix){
  const arr = fix.split(/\x01/g).map((e)=>{return e.split('=')});
  return new Map(arr);
}
```
Code to convert a map to a string which can be sent over the wire is not as simple:

```javascript
toFIXString(fixmap,calcFields={'bodylength':true, 'checksum':true, 'msgseqnum':true, 'sendingtime':true}){
  const SOH = '\x01';

  let tag8  = fixmap.get('8')  || false; fixmap.delete('8');//BeginString
  let tag9  = fixmap.get('9')  || false; fixmap.delete('9');//length
  let tag35 = fixmap.get('35') || false; fixmap.delete('35');//MsgType
  let tag10 = fixmap.get('10') || false; fixmap.delete('10');//checksum
  let tag34 = fixmap.get('34') || false; fixmap.delete('34');//MsgSeqNum
  let tag52 = fixmap.get('52') || false; fixmap.delete('52');//SendingTime

  let fixarr = Array.from(fixmap);
  let body_no_seqnum_sendtime = fixarr.map((e)=>{return e.join('=')}).join(SOH);

  let seqnum_sendtime = [];

  if(calcFields['sendingtime']) seqnum_sendtime.push('52='+FIXSession._getUTCTimeStamp());
  else if(tag52) seqnum_sendtime.push('52='+tag52);

  if(calcFields['msgseqnum']) seqnum_sendtime.push('34='+this.seqnum_counter.next());
  else if(tag34) seqnum_sendtime.push('34='+tag34);

  const body = ['35='+ tag35, seqnum_sendtime.join(SOH) , body_no_seqnum_sendtime,''].join(SOH);

  let header = []

  if(tag8) header.push('8='+tag8);

  if(calcFields['bodylength']) header.push('9='+(body.length ));
  else if(tag9) header.push('9='+tag9);

  const headbody = [header.join(SOH) , body].join(SOH);

  let tail = [];

  if(calcFields['checksum']) tail.push('10='+FIXSession._checksum(headbody));
  else if(tag10) tail.push('10='+tag10);

  const headbodytail = [headbody , tail.join(SOH),SOH].join('');

  return headbodytail;
}

```
The code above takes in a map containing user fields, strips out fields which need to be calculated, such as checksum, length, timestamp, etc. Calculates the erquired fields and adds them back in. User can choose to provide their own values for calculated fields (for example, if you want to send the strong sequence number on purpose to test some functionality).

Perhaps the most important function used in that logic is the checksum calculator:

```javascript
static _checksum(fix){
  var chksm = 0;
  for (var i = 0; i < fix.length; i++) { chksm += fix.charCodeAt(i);}

  chksm = chksm % 256;

  var checksumstr = '';
  if (chksm < 10) {
    checksumstr = '00' + (chksm + '');
  } else if (chksm >= 10 && chksm < 100) {
    checksumstr = '0' + (chksm + '');
  } else {
    checksumstr = '' + (chksm + '');
  }

  return checksumstr;
}
```

The code above calculates the checksum and returns the output in three digits. There are a few other functions, such as UTC time formatter which are not included since they are not very interesting.

### Sample client
I've shown the most important parts of the code. Let's write a simple FIX client which connects to an exchange or a broker and sends a logon message:

```javascript
//includes elided
const fix_session = new FIXSession( "FIX.4.2", 'SENDER', 'TARGET');
const heartbeater = new Heartbeater(fix_session);


const socket = new net.Socket();
socket.setEncoding('ascii');

heartbeater
  .pipe(new stream.Transform({transform(chunk,e,cb){console.log("OUTGOING:"+chunk.toString());cb(null,chunk);}}))
  .pipe(socket);

socket
  .pipe(new RegexFrameDecoder(/(8=.+?\x0110=\d\d\d\x01)/g))
  .pipe(new stream.Transform({transform(chunk,e,cb){console.log("INCOMING:"+chunk.toString());cb(null,chunk);}}))
  .on('data', (data)=>{
    const fix = data.toString();
    const fixmap = FIXSession.toMap(fix);

    if(FIXSession.isMsgType(fixmap, msgs["Logon"])){
      //kick off heartbeats
      heartbeater.enable(fixmap.get(fields['HeartBtInt']));
    }
  });

socket.on('close', ()=>{
  console.log('Disconnected');
  heartbeater.disable();
});

socket.connect(9878, 'localhost', ()=>{
  console.log('Connected');
  //Send logon
  const logon_ = fix_session.create_msg(msgs['Logon'], {[fields['HeartBtInt']]:'10', [fields['EncryptMethod']]:'0'});
  logon_.set(fields['HeartBtInt'], '10');
  heartbeater.write(fix_session.toFIXString(logon_));
});
```
The code above creates a FIXSession object, a heart beat manager, creates streams which extract individual messages, adds logging to incoming and outgoing messages, sends a logon and extrats heart beat time from the logon response.

### Sample server (with order execution logic)
I tested this code by launching JQuickFixnEngine's order sender. Part of the test inlcuded sending an order from the GUI and expecting an acknolwledgement and an execution. The following code shows how this is done:

```javascript
//includes elided
const server = net.createServer((socket) => {
  socket.setEncoding('ascii')
  let fix_session = null;//new FIXSession( "FIX.4.2", 'TARGET', 'SENDER');
  let heartbeater = null;//new Heartbeater(fix_session);


  console.log(`${socket.remoteAddress} connected`);

  socket
    .pipe(new RegexFrameDecoder(/(8=.+?\x0110=\d\d\d\x01)/g))
    .pipe(new stream.Transform({transform(chunk,e,cb){console.log("INCOMING:"+chunk.toString());cb(null,chunk);}}))
    .on('data', (data)=>{
      const fix = data.toString();
      const fixmap = FIXSession.toMap(fix);

      if(FIXSession.isMsgType(fixmap, msgs["Logon"])){
        //create session with correct compids
        fix_session = new FIXSession("FIX.4.2", fixmap.get(fields['TargetCompID']), fixmap.get(fields['SenderCompID']));
        heartbeater = new Heartbeater(fix_session);
        heartbeater
        .pipe(new stream.Transform({transform(chunk,e,cb){console.log("OUTGOING:"+chunk.toString());cb(null,chunk);}}))
        .pipe(socket);

        //kick off heartbeats
        const heartbtint = fixmap.get(fields['HeartBtInt']);
        heartbeater.enable(heartbtint);

        //respond to logon
        const logon_ = fix_session.create_msg(msgs['Logon'], {[fields['HeartBtInt']]:heartbtint, [fields['EncryptMethod']]:'0'});
        heartbeater.write(fix_session.toFIXString(logon_));
      }

      if(FIXSession.isMsgType(fixmap, msgs["NewOrderSingle"])){
        //ack the order
        const orderid = fix_session.orderid_counter.next();

        const ack = fix_session.create_msg(msgs['ExecutionReport']);
        ack.set(fields['ExecID'],fix_session.execid_counter.next());
        ack.set(fields['OrderID'],orderid);
        ack.set(fields['ClOrdID'],fixmap.get(fields['ClOrdID']));
        ack.set(fields['ExecType'], enums[fields['ExecType']]['NEW']);
        ack.set(fields['ExecTransType'], enums[fields['ExecTransType']]['NEW']);
        ack.set(fields['OrdStatus'], enums[fields['OrdStatus']]['NEW']);
        ack.set(fields['Side'], fixmap.get(fields['Side']));
        ack.set(fields['Symbol'], fixmap.get(fields['Symbol']));
        ack.set(fields['LeavesQty'], fixmap.get(fields['OrderQty']));
        ack.set(fields['CumQty'], '0');
        ack.set(fields['AvgPx'], '10');//execute everything at $10

        heartbeater.write(fix_session.toFIXString(ack));

        //just fill everything
        const fill = fix_session.create_msg(msgs['ExecutionReport']);
        fill.set(fields['ExecID'],fix_session.execid_counter.next());
        fill.set(fields['OrderID'],orderid);
        fill.set(fields['ClOrdID'],fixmap.get(fields['ClOrdID']));
        fill.set(fields['ExecType'], enums[fields['ExecType']]['FILL']);
        fill.set(fields['ExecTransType'], enums[fields['ExecTransType']]['NEW']);
        fill.set(fields['OrdStatus'], enums[fields['OrdStatus']]['FILLED']);
        fill.set(fields['Side'], fixmap.get(fields['Side']));
        fill.set(fields['Symbol'], fixmap.get(fields['Symbol']));
        fill.set(fields['LeavesQty'], '0');
        fill.set(fields['CumQty'], fixmap.get(fields['OrderQty']));
        fill.set(fields['AvgPx'], '10');//execute everything at $10

        heartbeater.write(fix_session.toFIXString(fill));
      }

  });

  socket.on('close', ()=>{
    console.log(`${socket.remoteAddress} disconnected`)
    heartbeater.disable();
  });


}).listen(9878,() => {
  console.log('opened server on', server.address());
});
```

The most interesting part of that code should be how the acknowledgement and fill messages are created. At this point many o fyou should be crying out for an API which hides away all this detail, perhaps even a DSL which hides away message creation detail and message relationship management. Unfortunately that remains to be done, perhaps for a future post or client work<sup>[5](#footnote5)</sup>.

### No more code
Near the end of the last section, you were seeing lots of code. Keep in mind that the whole implementation, the common code, the test client, the test server, the frame decoder, the heart beat manager and all the code I didn't include in this post adds up to less than 400 lines. Sure, there are many features I didni't include[1,2,3,4] but this is still enough to be useful.

Given this base, one can build many productivity enhancing tools such as a dummy exchange for testing real-time system, a proxy or a router, a GUI for interactive FIX message creation, etc. Here is a preview of of an upcoming change to [http://fixparser.targetcompid.com](http://fixparser.targetcompid.com) which will take real-time messages being published to it (instead of just pasting in batch messages). Use node's pipe mechanism to intecept incoming and outgoing messages and send them over a websocket :

<div style="margin: 0 auto;width: 100%;">
<img src="/assets/trading-tools-in-javascript/streamingfixparser.gif" width="100%">
</div>
> ###### Buyer is willing to pay what a seller is charging, matched!


### Why Javascript?
Trading industry generally employs programmers who work on server side code that has nothing to do with the web. There is (relitively speaking) little front-end development, and even server frameworks such as servlets, J2EE or other web related frameworks are not part of main trading engine code. I've often worked on projects where there was no connection to any relational database (no JDBC or ODBC), no connection to any nosql and certainly no ORM.

In this environment, it is easy for trading software developers to be ignorant of the rich (and often overwhelming) ecosystem around ruby, python or javascript. Javascript is particularly interesting because no matter what you think of the language, it's interpreter is part of every single browser. You can open the dev toolbox of whatever browser you are using and have instant access to an interactive enviornment where you can type code and evaluate it. What's more, the interpreters are pretty good and only getting better!

The language itself has started evolving faster and when there are gaps in features or libraries, users fill them quickly. Websockets are trivial to use in node but frustratingly unfriendly in Java. JSON seems to have replaced XML as structured format of choice is trivial to use in Javascript (it essentially _is_ a subset of js). Javascript's ecosystem is dynamic, exciting and absurd. If ["Software is eating the world"](http://a16z.com/2016/08/20/why-software-is-eating-the-world/) then Javascript, or some other browser bsaed derivative, will surely start eating software written in other languages.

Web graphics can already be sent to the GPU, how long until a tensforflow like framework exists for Javascript? Jupyter notebook is spreading like wildfire among those at the intersection of science and computation, but why would we continue to tolerate requiring a python backend (and a server on which to run it) when a much more interactive notebook could exist wholly in the browser? When developing a graphical interface for some business app, it is silly to ignore web based technologies (either web apps or desktop solutions using web tech). It is easier to diff text in the browser and debugging regexes is, frankly, beautiful. Even something as mundane as FIX protocols are made easy to understanding using javascript on the web.

No, there is no way Javascript can replace your C++ trading engine, but that's not what this post is about. The goal of this post is to investigate concepts and technologies we don't get to use very much at work. Javascript, despite its ubiquity, is still an undervalued technology among trading developers (and non-trading developers as well).


<a name="footnote1">1</a>: Some colleagues think that FIX is nearing the end of its life. I disagree.

<a name="footnote2">2</a>: I only cover FIX 4.0 to 4.4.

<a name="footnote3">3</a>: Not so clean actually, I ignore repeating groups.

<a name="footnote4">4</a>: The code presented here doesn't check for _incoming_ heartbeats

<a name="footnote5">5</a>: Give me money
