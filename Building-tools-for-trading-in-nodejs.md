[very rough draft]

1. Introduction
   * why was this post written?
   * who is it for?
   * what does it talk about?
2. For non-trading developers: explain FIX
3. For trading developers: assure them why javascript can't be an alternative to c/c++/java/fpga
4. Why javascript, why no python, ruby, etc.?
5. Implementation
   * missing pieces (repeating groups, seq num preservation)
6. Future directions
   * integration with fixparser.targetcompid.com
   * an exchange simulator
   * a GUI FIX client
   * going beyond FIX 4.0-4.4?
   * enriching existing FIX references with more info (commons messages and fields, message relationships, etc.)


Checksum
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

Create message
```javascript
  create_msg(type, additional_fields={}){//make create_msg static again
    const m = new Map();
    m.set('35',type);//MsgType
    m.set('8',this.beginstring);//BeginString
    m.set('49',this.sendercompid);//SenderCompID
    m.set('56',this.targetcompid);//TargetCompID

    for(let key of Object.keys(additional_fields)){
      m.set(key, additional_fields[key]);
    }

    return m;
  }
```

Convert to FIX string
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
    //fixarr.pop();//Array.from seems to add an empty element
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

    //console.log(headbodytail);
    return headbodytail;

  }
}
```

Client
```javascript
#!/usr/bin/node
'use strict';

const net    = require('net');
const stream = require('stream');

const RegexFrameDecoder = require('./RegexFrameDecoder.js');
const FIXSession  = require('./FIXSession.js');
const Heartbeater = require('./Heartbeater.js');

const msgs   = require('./msgs42.json');
const fields = require('./fields42.json');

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

Server
```javascript
const net    = require('net');
const stream = require('stream');

const RegexFrameDecoder = require('./RegexFrameDecoder.js');
const FIXSession = require('./FIXSession.js');
const Heartbeater = require('./Heartbeater.js');

const msgs   = require('./msgs42.json');
const fields = require('./fields42.json');
const enums  = require('./enums42.json');
const fix42 = require('./msgs_detail_42.json');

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