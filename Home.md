`from BaseHTTPServer import BaseHTTPRequestHandler, HTTPServer`
`import SocketServer`
`import json`

`from uritools import urisplit`

`class textType:`
    `def __init__(self):`
        `self.recipient = " "`
        `self.messages = []`

`class S(BaseHTTPRequestHandler):`

    `texts = ["test", "test2"]`

    `two = textType() `
    `two.recipient = "447849360029"`
    `two.messages.append("this is the preloaded-message")`

    `text2 = [two]`

    `def _set_headers(self):`
        `self.send_response(200)`
        `self.send_header('Content-type', 'text/html')`
        `self.end_headers()`

    `def do_GET(self):`
	`print " "`

	`for chain in self.text2:`
	    `print chain.recipient`
	    `print chain.messages`

	`print " "`

	`# someone is requesting a message`
	`self._set_headers()`

	`# parse the request parameeters`
	`components = urisplit(self.path)`
	`dictionary = components.getquerydict()`

	`# if a number wasnt passed`
	`try:`
	    `if u'number' not in dictionary:`
	        `print "Invalid Request"`
	        `self.send_response(400)`

	    `number = (components.getquerydict()['number'])[0].encode("utf-8")`

	`except:`
	    `# someone has made a funny request`
	    `print "Invalid Request"`
	    `self.send_response(400)`

	`print "recipient request: " + number`

	`# try collecting a message and returning it`
	`try:`
	    `success = False`
	    `for chain in self.text2:`
		`print chain.recipient + number`
                `if str(chain.recipient) == str(number):`
		    `print "Chain found for: " + number`
		    `message = chain.messages.pop(0)`
		    `print "Message: " + message`
		    `self.wfile.write(message)`
		    `success = True`
		    `break`

	    `# if we didnt find a recipient`
	    `if not success:`
		`print "No stream exists for: " + number`
		`self.send_response(406)`
	    

        `except:`
	    `print "No more messages available for: " + number`
	    `self.send_response(400)`

	`print " "`

    `def do_HEAD(self):`
        `self._set_headers()`

    `def do_POST(self):`
	`global texts`
	`print " "`
        `# Doesn't do anything with posted data`
        `content_length = int(self.headers['Content-Length']) # <--- Gets the size of data`
        `post_data = self.rfile.read(content_length) # <--- Gets the data itself`
        `print post_data # <-- Print post data`

	`# grab the recipient`
	`o = json.loads(post_data)`
	`recipient = o['data']['destination'].encode("utf-8")`
	`print "Message Recieved for: " + recipient`

	`# now lets check to see if the chain already exists`
	`success = False`
	`for chain in self.text2:`
	    `print chain.recipient + recipient`
	    `if chain.recipient == recipient:`
		`print "Chain Exists for: " + recipient`
		`success = True`
		`print "Appending the message to the chain"`
		`chain.messages.append(post_data)`
		`break`

	`if not success:`
	    `print "No chain found, Generating new chain for: " + recipient`
	    `newt = textType()`
	    `newt.recipient = recipient`
	    `newt.messages.append(post_data)`
	    `print newt.recipient`
	    `print newt.messages`
	    `self.text2.append(newt)`

        `#self.texts.append(post_data)`
        `self._set_headers()`
	`print " "`


`def run(server_class=HTTPServer, handler_class=S, port=80):`
    `server_address = ('', port)`
    `httpd = server_class(server_address, handler_class)`
    `print 'Starting httpd...'`
    `httpd.serve_forever()`

`if __name__ == "__main__":`
    `from sys import argv`

    `if len(argv) == 2:`
        `run(port=int(argv[1]))`
    `else:`
        `run()`
