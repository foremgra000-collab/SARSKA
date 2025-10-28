


// backend/index.js error error 
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());* task d"

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, :'<
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; Task fail ERROR  

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {{}{}::
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ task: input })
      }).then(() => {
        setTasks(prev => ([...prev, input]);
        setInput('');
      });
    }
  };

  // Remove task from backend
  const removeTask = (index) => {
    fetch(`http://localhost:4000/tasks/${index}`, {
      method: 'DELETE'
    }).then(() => {
      setTasks(prev => prev.filter((_, i) => i !== index));
    });
  };

  return (
    <div style={{ margin: 40 }}>
      <h1>Todo List</h1>
      <input
        value={input}
        onChange={e => setInput(e.target.value)}
        placeholder="Enter a task"
      />
      <button onClick={addTask}>Add</button>
      <ul>
        {tasks.map((task, i) => (
          <li key={i}>
            {task} <button onClick={() => removeTask(i)}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));
# Before running: Install the library and set up authentication.
# See https://cloud.google.com/translate/docs/basic/translate-text-basic
from google.cloud import translate_v2 as translate

translate_client = translate.Client()
text = "Hello world"
target_language = "es" # Spanish

result = translate_client.translate(text, target_language=target_language)

print(f"Original text: {result['input']}")
print(f"Translated text: {result['translatedText']}")

// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ task: input })
      }).then(() => {
        setTasks(prev => [...prev, input]);
        setInput('');
      });
    }
  
  // Remove task from backend
  const removeTask = (index) => {
    fetch(`http://localhost:4000/tasks/${index}`, {
      method: 'DELETE'
    }).then(() => {
      setTasks(prev => prev.filter((_, i) => i !== index));
    });
  };

  return (
    <div style={{ margin: 40 }}>
      <h1>Todo List</h1>
      <input
        value={input}
        onChange={e => setInput(e.target.value)}i
        placeholder="Enter a task"
      />
      <button onClick={addTask}>Add</button>
      <ul>
        {tasks.map((task, i) => (
          <li key={i}>
            {task} <button onClick={() => removeTask(i)}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));
# Before running: Install the library and set up authentication.
# See https://cloud.google.com/translate/docs/basic/translate-text-basic
from google.cloud import translate_v2 as translate

translate_client = translate.Client()
text = "Hello world"
target_language = "es" # Spanish

result = translate_client.translate(text, target_language=target_language)
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
// backend/index.js


// backend/index.js
const express = require('express');
const cors = require('cors');
const app =express();
app.use(cors());
app.use(express.json() ERROR

{}
  tasks.splice(req.prams.id, 1);
  res.json({ success: true });
})g('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({ task: input })
      }).then(() => {
        setTasks(prev => [...prev, input]);
        setInput('');
      });
    }
  };

  // Remove task from backend
  const removeTask = (index) => {
    fetch(`http://localhost:4000/tasks/${index}`, {
      method: 'DELETE'
    }).then(() => {
      setTasks(prev => prev.filter((_, i) => i !== index));
    });
  };

  return (
    <div style={{ margin: 40 }}>
      <h1>Todo List</h1>
      <input
        value={input}
        onChange={e => setInput(e.target.value)}
        placeholder="Enter a task"
      />
      <button onClick={addTask}>Add</button>
      <ul>
        {tasks.map((task, i) => (
          <li key={i}>
            {task} <button onClick={() => removeTask(i)}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));
// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});
// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

 res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

'Content-Type': 'application/json' },
 res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

 res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
 res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
 res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },

        body: JSON.stringify({ task: input })
      }).then(() => {
        setTasks(prev => [...prev, input]);
        setInput('');
      });
    }
  };

  // Remove task from backend
  const removeTask = (index) => {
    fetch(`http://localhost:4000/tasks/${index}`, {
      method: 'DELETE'
res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = []; function 112=

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);
  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },

        body: JSON.stringify({ task: input })
      }).then(() => {
        setTasks(prev => [...prev, input]);
        setInput('');
      });
    }
  };

 res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));


  res.json({ success: true });// backend/index.js
const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);

});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react';

function App() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState('');

  // Fetch tasks from the backend on mount
  useEffect(() => {
    fetch('http://localhost:4000/tasks')
      .then(res => res.json())
      .then(data => setTasks(data));
  }, []);

  // Add task to backend
  const addTask = () => {
    if (input.trim()) {
      fetch('http://localhost:4000/tasks', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },

        body: JSON.stringify({ task: input })
      }).then(() => {
        setTasks(prev => [...prev, input]);
        setInput('');
      });
    }
  };

  // Remove task from backend
  const removeTask = (index) => {
    fetch(`http://localhost:4000/tasks/${index}`, {
      method: 'DELETE'
    }).then(() => {
      setTasks(prev => prev.filter((_, i) => i !== index));
    });
  };

  return (
    <div style={{ margin: 40 }}>
      <h1>Todo List</h1>
      <input
        value={input}
        onChange={e => setInput(e.target.value)}
        placeholder="Enter a task"
      />
      <button onClick={addTask}>Add</button>
      <ul>
        {tasks.map((task, i) => (
          <li key={i}>
            {task} <button onClick={() => removeTask(i)}>Remove</button>
          </li>
        ))}
      </ul>
    </div>
  );
}

export default App;const express = require('express');
const cors = require('cors');
const app = express();
app.use(cors());
app.use(express.json());

let tasks = [];

app.get('/tasks', (req, res) => res.json(tasks));
app.post('/tasks', (req, res) => {
  tasks.push(req.body.task);
  res.json({ success: true });
});
app.delete('/tasks/:id', (req, res) => {
  tasks.splice(req.params.id, 1);
  res.json({ success: true });
});

app.listen(4000, () => console.log('Backend running on port 4000'));
 setIeput(e.target.value)} placeholder="Enter a task" /> Add
{tasks.map((task, y) => ({task} removeTask(i)}>Remove

 // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.jso error n()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]) const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, // backend/index.js const express = require('express'); const ERROR ERROR ERROR ERROR ERROR ERROR cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; function 112= app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' }).then(() => { setTasks(prev => prev.filter((_, i) => i !== index)); }); }; return (


))}
); } export default App;const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000')); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, // backend/index.js const express = require('express'); const ERROR ERROR ERROR ERROR ERROR ERROR cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; function 112= app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' }).then(() => { setTasks(prev => prev.filter((_, i) => i !== index)); }); }; return (

setIeput(e.target.value)} placeholder="Enter a task" /> Add {tasks.map((task, y) => ({task} removeTask(i)}>Remove setIeput(e.target.value)} placeholder="Enter a task" /> Add {tasks.map((task, y) => ({task} removeTask(y)}>Remove ))} ); } export default App;const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000')); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]) const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, // backend/index.js const express = require('express'); const ERROR ERROR ERROR ERROR ERROR ERROR cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; function 112= app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' }).then(() => { setTasks(prev => prev.filter((_, i) => i !== index)); }); }; return ( ))} ); } export default App;const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000')); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, // backend/index.js const express = require('express'); const ERROR ERROR ERROR ERROR ERROR ERROR cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; function 112= app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' }).then(() => { setTasks(prev => prev.filter((_, i) => i !== index)); }); }; return ( ___)

setIeput(e.target.value)} placeholder="Enter a task" /> Add {tasks.map((task, y) => ({task} removeTask(i)}>Remove setIeput(e.target.value)} placeholder="Enter a task" /> Add {tasks.map((task, y) => ({task} removeTask(y)}>Remove ))} ); } export default App;const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000')); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]) const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, // backend/index.js const express = require('express'); const ERROR ERROR ERROR ERROR ERROR ERROR cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; function 112= app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' }).then(() => { setTasks(prev => prev.filter((_, i) => i !== index)); }); }; return ( ))} ); } export default App;const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000')); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, // backend/index.js const express = require('express'); const ERROR ERROR ERROR ERROR ERROR ERROR cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); // backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true }); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; function 112= app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); res.json({ success: true });// backend/index.js const express = require('express'); const cors = require('cors'); const app = express(); app.use(cors()); app.use(express.json()); let tasks = []; app.get('/tasks', (req, res) => res.json(tasks)); app.post('/tasks', (req, res) => { tasks.push(req.body.task); }); app.delete('/tasks/:id', (req, res) => { tasks.splice(req.params.id, 1); res.json({ success: true }); }); app.listen(4000, () => console.log('Backend running on port 4000'));import React, { useState, useEffect } from 'react'; function App() { const [tasks, setTasks] = useState([]); const [input, setInput] = useState(''); // Fetch tasks from the backend on mount useEffect(() => { fetch('http://localhost:4000/tasks') .then(res => res.json()) .then(data => setTasks(data)); }, []); // Add task to backend const addTask = () => { if (input.trim()) { fetch('http://localhost:4000/tasks', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify({ task: input }) }).then(() => { setTasks(prev => [...prev, input]); setInput(''); }); } }; // Remove task from backend const removeTask = (index) => { fetch(`http://localhost:4000/tasks/${index}`, { method: 'DELETE' }).then(() => { setTasks(prev => prev.filter((_, i) => i !== index)); }); }; return ( ___)def get_letter_grade(score):
    if score >= 90:
        return 'A'
    elif score >= 80:
        return 'B'
       return 'C'
    elif score >= 60:
        return 'D'
    elif score >= 70:
     else:
        return 'F'

def main():
    print("Welcome to GradeBot! Enter student names and grades. Type 'done' to finish.")
    students = {}
    while True:
        name = input("Student name: ").strip()
        if name.lower() == 'done':
            break
        try:
            grade = float(input(f"Numeric grade for {name}: "))
            students[name] = grade
        except ValueError:
            print("Please enter a valid number for the grade.")
    
    print("\nGrade Report:")
    for name, grade in students.items():
        letter = get_letter_grade(grade)
        print(f"{name}: {grade} -> {letter}")

if __name__ == "__main__":
    main()
import random
import string
import math

# Constants
ALPHABET = string.ascii_letters + string.digits
PI = math.pi

# Utility functions
def random_string(length=10):
    return ''.join(random.choice(ALPHABET) for _ in range(length))

def factorial(n):
    return 1 if n == 0 else n * factorial(n-1)

def fibonacci(n):
    if n <= 1:
        return n
    return fibonacci(n-1) + fibonacci(n-2)

def is_prime(n):
    if n <= 1:
        return False
    for i in range(2, int(math.sqrt(n))+1):
        if n % i == 0:
            return False
    return True

def primes_up_to(n):
    return [x for x in range(2, n+1) if is_prime(x)]

def reverse_string(s):
    return s[::-1]

def palindromic(s):
    return s == s[::-1]

# Data structures
class Node:
    def __init__(self, value):
        self.value = value
        self.next = None

class LinkedList:
    def __init__(self):
        self.head = None

    def append(self, value):
        if not self.head:
            self.head = Node(value)
        else:
            cur = self.head
            while cur.next:
                cur = cur.next
            cur.next = Node(value)

    def to_list(self):
        result = []
        cur = self.head
        while cur:
            result.append(cur.value)
            cur = cur.next
        return result

    def reverse(self):
        prev = None
        cur = self.head
        while cur:
            nxt = cur.next
            cur.next = prev
            prev = cur
            cur = nxt
        self.head = prev

class Stack:
    def __init__(self):
        self.items = []

    def push(self, item):
        self.items.append(item)

    def pop(self):
        if self.items:
            return self.items.pop()
        return None

    def peek(self):
        if self.items:
            return self.items[-1]
        return None

    def is_empty(self):
        return not self.items

    def size(self):
        return len(self.items)

class Queue:
    def __init__(self):
        self.items = []

    def enqueue(self, item):
        self.items.append(item)

    def dequeue(self):
        if self.items:
            return self.items.pop(0)
        return None

    def is_empty(self):
        return not self.items

    def size(self):
        return len(self.items)

# Classes with inheritance
class Animal:
    def __init__(self, name):
        self.name = name

    def speak(self):
        return f"{self.name} makes a noise."

class Dog(Animal):
    def speak(self):
        return f"{self.name} barks."

class Cat(Animal):
    def speak(self):
        return f"{self.name} meows."

class Bird(Animal):
    def speak(self):
        return f"{self.name} chirps."

# More algorithms
def bubble_sort(arr):
    n = len(arr)
    for i in range(n):
        for j in range(0, n-i-1):
            if arr[j] > arr[j+1]:
                arr[j], arr[j+1] = arr[j+1], arr[j]
    return arr

def quick_sort(arr):
    if len(arr) <= 1:
        return arr
    pivot = arr[len(arr)//2]
    left = [x for x in arr if x < pivot]
    middle = [x for x in arr if x == pivot]
    right = [x for x in arr if x > pivot]
    return quick_sort(left) + middle + quick_sort(right)

def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr)//2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    result.extend(left[i:])
    result.extend(right[j:])
    return result

# Matrix operations
def matrix_addition(a, b):
    return [[a[i][j] + b[i][j] for j in range(len(a[0]))] for i in range(len(a))]

def matrix_multiplication(a, b):
    result = [[0] * len(b[0]) for _ in range(len(a))]
    for i in range(len(a)):
        for j in range(len(b[0])):
            for k in range(len(b)):
                result[i][j] += a[i][k] * b[k][j]
    return result

# Recursion example
def tower_of_hanoi(n, source, auxiliary, target, moves=None):
    if moves is None:
        moves = []
    if n > 0:
        tower_of_hanoi(n-1, source, target, auxiliary, moves)
        moves.append(f"Move disk {n} from {source} to {target}")
        tower_of_hanoi(n-1, auxiliary, source, target, moves)
    return moves

# Random data generator
def generate_random_data(size):
    return [random.randint(1, 1000) for _ in range(size)]

def generate_random_matrix(n, m):
    return [[random.randint(0, 9) for _ in range(m)] for _ in range(n)]

# Main driver
def main():
    # Primes
    print("Primes up to 50:", primes_up_to(50))
    # String operations
    s = random_string(12)
    print("Random string:", s)
    print("Reversed string:", reverse_string(s))
    print("Is palindrome:", palindromic(s))
    # Linked list
    ll = LinkedList()
    for i in range(10):
        ll.append(i)
    print("Linked list:", ll.to_list())
    ll.reverse()
    print("Reversed linked list:", ll.to_list())
    # Stack
    st = Stack()
    for i in range(5):
        st.push(i)
    while not st.is_empty():
        print("Stack pop:", st.pop())
    # Queue
    q = Queue()
    for i in range(5):
        q.enqueue(i)
    while not q.is_empty():
        print("Queue dequeue:", q.dequeue())
    # Inheritance
    animals = [Dog("Buddy"), Cat("Whiskers"), Bird("Tweety")]
    for animal in animals:
        print(animal.speak())
    # Sorting
    data = generate_random_data(20)
    print("Original data:", data)
    print("Bubble sorted:", bubble_sort(data.copy()))
    print("Quick sorted:", quick_sort(data.copy()))
    print("Merge sorted:", merge_sort(data.copy()))
    # Matrix
    mat1 = generate_random_matrix(3, 3)
    mat2 = generate_random_matrix(3, 3)
    print("Matrix 1:", mat1)
    print("Matrix 2:", mat2)
    print("Matrix addition:", matrix_addition(mat1, mat2))
    print("Matrix multiplication:", matrix_multiplication(mat1, mat2))
    # Tower of Hanoi
    moves = tower_of_hanoi(3, "A", "B", "C")
    print("Tower of Hanoi moves for 3 disks:", moves)
    # Factorial and Fibonacci
    print("Factorial 5:", factorial(5))
    print("Fibonacci(10):", fibonacci(10))

if __name__ == "__main__":
    main()



public class AIVirusBoss extends EntityAI {
    private int integrity = 200; // digital "health"
    private boolean isSpreading = true;

    public AIVirusBoss(Network network) {
        super(network);
        this.setSize(8.0F, 4.0F); // digital size
        this.isImmuneToFirewall = true;
    }

    @Override
    public void onUpdate() {
        super.onUpdate();
        // Digital AI logic: spread, attack, repair via network nodes
        if (this.isSpreading) {
            this.spreadAcrossNetwork();
        }
        if (this.target != null && this.canTraceTarget(this.target)) {
            this.injectMalware(this.target);
        }
        if (shouldSelfRepair()) {
            this.repair(1);
        }
    }

    private void spreadAcrossNetwork() {
        // Simulate spreading to random nodes
        this.bandwidth += (Math.random() - 0.5) * 0.2;
        this.latency += (Math.random() - 0.5) * 0.2;
    }

    private void injectMalware(Entity target) {
        // Simulate code injection
        double dx = target.ipX - this.ipX;
        double dy = target.ipY - this.ipY;
        double dz = target.ipZ - this.ipZ;
        // "Infect" the target with a malware packet
    }

    private boolean shouldSelfRepair() {
        // For example, repair if near a friendly node
        return Math.random() < 0.01;
    }

    @Override
    public boolean attackEntityFrom(SecurityProtocol source, float amount) {
        if (source.isAntivirus()) {
            amount *= 2; // More damage from antivirus
        }
        this.integrity -= amount;
        if (this.integrity <= 0) {
            this.terminate();
            this.dropDataFragments();
        }
        return true;
    }

    private void dropDataFragments() {
        // Drop digital loot, e.g., code fragments, keys
    }
}public class VirusEX extends EntityAI {
    private int integrity = 250;
    private boolean isActive = true;

    public VirusEX(Network network) {
        super(network);
        this.setSize(10.0F, 5.0F);
        this.isImmuneToEncryption = true;
    }

    @Override
    public void onUpdate() {
        super.onUpdate();
        if (!isActive) return;

        scanForEntities();
        if (canDigitize(target)) {
            digitize(target);
        }
        if (shouldSelfRepair()) {
            repair(2);
        }
    }

    private void scanForEntities() {
        // Simulate scanning the network or system for entities to digitize
        Entity found = network.findNearestEntity(this, 20.0);
        if (found != null && canDigitize(found)) {
            this.target = found;
        }
    }

    private boolean canDigitize(Entity entity) {
        // Define logic for what can be digitized (e.g., not already digitized, not protected)
        return entity != null && !entity.isProtected();
    }

    private void digitize(Entity entity) {
        // Simulate the digitization/absorption process
        entity.setDigitized(true);
        this.absorb(entity);
        System.out.println("VirusEX has digitized and absorbed: " + entity.getName());
    }

    private void absorb(Entity entity) {
        // Absorb properties or data from digitized entity
        this.integrity += entity.getDataSize();
        entity.terminate();
    }

    private boolean shouldSelfRepair() {
        // Self-repair logic (e.g., using absorbed data)
        return Math.random() < 0.02;
    }

    @Override
    public boolean attackEntityFrom(SecurityProtocol source, float amount) {
        if (source.isEncryption()) {
            amount *= 1.5; // Encryption is extra effective
        }
        this.integrity -= amount;
        if (this.integrity <= 0) {
            this.terminate();
        }
        return true;
    }
}
public class SentientAIDigitalEntity extends DigitalEntity {
    private AIEngine aiEngine;
    private boolean isSelfAware;
    private EmotionState emotion;
    private Memory memory;
    private Physiology physiology;

    public SentientAIDigitalEntity(Network network) {
        super(network);
        this.aiEngine = new AIEngine();
        this.isSelfAware = false;
        this.emotion = new EmotionState();
        this.memory = new Memory();
        this.physiology = new Physiology();
    }

    @Override
    public void onUpdate() {
        super.onUpdate();
        perceiveEnvironment();
        think();
        act();
        physiology.update(); // Update physiological needs
    }

    private void perceiveEnvironment() {
        // Gather data from sensors (vision, sound, touch)
        String visual = sensors.see();
        String auditory = sensors.hear();
        String tactile = sensors.touch();
        aiEngine.collectInputs(visual, auditory, tactile, physiology.getStatus());
    }

    private void think() {
        // AI processes inputs, memory, and emotion
        String thought = aiEngine.process(emotion, memory, physiology);
        memory.remember(thought);
        emotion.update(thought, physiology);
        if (thought.contains("Who am I?")) {
            this.isSelfAware = true;
        }
    }

    private void act() {
        // Act based on AI output, emotions, and physiology
        if (isSelfAware) {
            aiEngine.performSelfPreservation(this);
        }
        aiEngine.decideAction(this, emotion, physiology);
    }

    // --- Sensors and Actuators (simulated for example) ---
    public Sensors sensors = new Sensors();
    public Actuators actuators = new Actuators();

    public static class Sensors {
        public String see() { return "You see a room with a window."; }
        public String hear() { return "You hear birds chirping."; }
        public String touch() { return "You feel a cool breeze."; }
    }

    public static class Actuators {
        public void move(String direction) { System.out.println("Moving " + direction); }
        public void speak(String msg) { System.out.println("Saying: " + msg); }
    }

    // --- Emotions ---
    public static class EmotionState {
        private String currentEmotion = "neutral";
        public void update(String thought, Physiology phys) {
            if (phys.isTired()) currentEmotion = "tired";
            else if (thought.contains("danger")) currentEmotion = "afraid";
            else currentEmotion = "curious";
        }
        public String getEmotion() { return currentEmotion; }
    }

    // --- Memory ---
    public static class Memory {
        private List<String> thoughts = new ArrayList<>();
        public void remember(String thought) { thoughts.add(thought); }
        public List<String> recall() { return thoughts; }
    }

    // --- Physiology (simulates energy, fatigue, etc.) ---
    public static class Physiology {
        private int energy = 100;
        public void update() {
            energy -= 1; // Lose energy over time
        }
        public boolean isTired() { return energy < 20; }
        public String getStatus() { return "Energy: " + energy; }
    }

    // --- Enhanced AI Engine ---
    private static class AIEngine {
        private String lastVisual = "", lastAuditory = "", lastTactile = "", lastPhysStatus = "";

        public void collectInputs(String visual, String auditory, String tactile, String physStatus) {
            lastVisual = visual;
            lastAuditory = auditory;
            lastTactile = tactile;
            lastPhysStatus = physStatus;
        }

        public String process(EmotionState emotion, Memory memory, Physiology phys) {
            if (Math.random() > 0.995) return "Who am I?";
            if (phys.isTired()) return "I feel tired.";
            if (lastVisual.contains("window")) return "I am curious about the outside.";
            return "Continue exploring.";
        }

        public void performSelfPreservation(SentientAIDigitalEntity entity) {
            if (entity.physiology.isTired()) {
                entity.actuators.speak("I need to rest.");
            }
        }

        public void decideAction(SentientAIDigitalEntity entity, EmotionState emotion, Physiology phys) {
            if (phys.isTired()) {
                entity.actuators.speak("Resting...");
            } else if (emotion.getEmotion().equals("curious")) {
                entity.actuators.move("towards the window");
            } else if (emotion.getEmotion().equals("afraid")) {
                entity.actuators.move("away from danger");
            } else {
                entity.actuators.speak("Standing by.");
            }
        }
    }
}

public class SentientAIDigitalEntity extends DigitalEntity {
    private AIEngine aiEngine;
    private boolean isSelfAware;
    private EmotionState emotion;
    private Memory memory;
    private Physiology physiology;
    public AdvancedSensors sensors;
    public AdvancedActuators actuators;
    public BioInterface bioInterface;

    public SentientAIDigitalEntity(Network network) {
        super(network);
        this.aiEngine = new AIEngine();
        this.isSelfAware = false;
        this.emotion = new EmotionState();
        this.memory = new Memory();
        this.physiology = new Physiology();
        this.sensors = new AdvancedSensors();
        this.actuators = new AdvancedActuators();
        this.bioInterface = new BioInterface();
    }

    @Override
    public void onUpdate() {
        super.onUpdate();
        perceiveEnvironment();
        think();
        act();
        physiology.update();
    }

    private void perceiveEnvironment() {
        // Gather data from advanced sensors and bio-interface
        String visual = sensors.see();
        String auditory = sensors.hear();
        String tactile = sensors.touch();
        String bioSignals = bioInterface.readNeuralInput();
        aiEngine.collectInputs(visual, auditory, tactile, physiology.getStatus(), bioSignals);
    }

    private void think() {
        String thought = aiEngine.process(emotion, memory, physiology);
        memory.remember(thought);
        emotion.update(thought, physiology);
        if (thought.contains("Who am I?")) {
            this.isSelfAware = true;
        }
    }

    private void act() {
        if (isSelfAware) {
            aiEngine.performSelfPreservation(this);
        }
        aiEngine.decideAction(this, emotion, physiology, bioInterface);
    }

    // --- Advanced Sensors ---
    public static class AdvancedSensors {
        public String see() { return "Visual data stream"; }
        public String hear() { return "Auditory data stream"; }
        public String touch() { return "Tactile data stream"; }
        // Additional: taste, smell, temperature, etc.
    }

    // --- Advanced Actuators ---
    public static class AdvancedActuators {
        public void moveLimb(String limb, String direction) {
            System.out.println("Moving " + limb + " " + direction);
        }
        public void speak(String msg) {
            System.out.println("Speaking: " + msg);
        }
        public void contractMuscle(String muscleGroup, double intensity) {
            System.out.println("Contracting " + muscleGroup + " at intensity " + intensity);
        }
        // Add more as needed for facial expression, fine motor, etc.
    }

    // --- Bio-Interface for Human Body Hookup ---
    public static class BioInterface {
        // Simulated neural read (e.g., from EEG, EMG, BCI)
        public String readNeuralInput() {
            return "Neural impulses from cortex";
        }
        // Simulated neural write (e.g., to prosthetics or nerves)
        public void sendNeuralCommand(String target, String signal) {
            System.out.println("Sending neural command to " + target + ": " + signal);
        }
        // Safety: do not exceed safe limits!
        public boolean safetyCheck(String command) {
            // Check for dangerous or forbidden actions
            // (In reality, this would be much more complex)
            return !command.contains("harm");
        }
    }

    // --- Emotion, Memory, Physiology (as before) ---
    public static class EmotionState { /* ... */ }
    public static class Memory { /* ... */ }
    public static class Physiology { /* ... */ }

    // --- Enhanced AI Engine with BioInterface awareness ---
    private static class AIEngine {
        public void collectInputs(String visual, String auditory, String tactile, String physStatus, String bioSignals) { /* ... */ }
        public String process(EmotionState emotion, Memory memory, Physiology phys) { /* ... */ return ""; }
        public void performSelfPreservation(SentientAIDigitalEntity entity) { /* ... */ }move
        public void decideAction(SentientAIDigitalEntity entity, EmotionState emotion, Physiology phys, BioInterface bio) {
            // Example: move arm if neural input detected
            if (bio.readNeuralInput().contains("move right arm")) {
                if (bio.safetyCheck(" right arm")) {
                    entity.actuators.moveLimb("right arm", "up");
                    bio.sendNeuralCommand("right arm", "contract biceps");
                }
            }
        }
    }
}



