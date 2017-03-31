### Input
`{`
	`"utterance" : "<what user originally spoke or talk/typed>",`
	`"activity": "<type of duty this utterance is related to, using this map to a bot>"`
	`"language": "en",`
	`"context": {`
		`"entities": [{ "name": "<name of identified entity", "value": "<value of the identified entity, if not found, will be empty"}]`
	`}`
`}`

### Output
`{`
	`"results": {`
		`"utterance" : "<what user originally spoke or talk/typed>",`
		`"activity": "<type of duty this utterance is related to>"`
		`"language": "en",`
		`"found": "<status of intent identification true/false>"`
		`"intention": {`
			`"intent": "<Identified intent>",`
			`"status": "<status of conversation complete/incomplete/",`
			`"confidence": "<%age confidence>",`
			`"replies": [`
				`{`
					`"reply": "<Whatever the question or response we should give to user",`
					`"type": "<type of reply, such confirm action complete,ambiguity,missing information>",`
					`"seekEntities": {`
						`"entities": ["members","story"]`
					`}`
				`}`
			`],`
			`"entities": [{ "name": "<name of identified entity", "value": "<value of the identified entity, if not found, will be empty"}]`
		`}`
	`},`
	`"start": "<timestamp of START of processing>",`
	`"end": "<timestamp of END of processing>",`
	`"errors": [{"error": "error message", "hint": "any other details related to error"}]`
`}`

##### Example

`{`
	`"results": {`
		`"utterance" : "create project lucy1233",`
		`"activity": "SCRUM"`
		`"language": "en",`
		`"found": "found"`
		`"intention": {`
			`"intent": "create-project",`
			`"status": "missingInfo",`
			`"confidence": "1",`
			`"replies": [`
				`{`
					`"reply": "enter members name",`
					`"type": "incomplete",`
					`"seekEntities": {`
						`"entities": ["members"]`
					`}`
				`}`
			`],`
			`"entities": [{ "name": "project", "value": "project"},{ "name": "project_name", "value": "lucy1233"}]`
		`}`
	`},`
	`"start": "<timestamp of START of processing>",`
	`"end": "<timestamp of END of processing>",`
	`"errors": [{"error": "error message", "hint": "any other details related to error"}]`
`}`