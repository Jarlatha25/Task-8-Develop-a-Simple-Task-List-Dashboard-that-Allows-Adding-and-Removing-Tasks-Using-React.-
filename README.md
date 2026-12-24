# Task-8-Develop-a-Simple-Task-List-Dashboard-that-Allows-Adding-and-Removing-Tasks-Using-React.-
import React, { useState } from "react";
import "./App.css";

function App() {
  const [task, setTask] = useState("");
  const [tasks, setTasks] = useState([]);

  const addTask = (e) => {
    e.preventDefault();

    if (task.trim() === "") {
      alert("Please enter a task!");
      return;
    }

    const newTask = {
      id: Date.now(),
      name: task.trim(),
      completed: false
    };

    setTasks((prev) => [...prev, newTask]);
    setTask("");
  };

  const deleteTask = (id) => {
    setTasks((prev) =>
      prev.filter((item) => item.id !== id)
    );
  };

  const toggleTask = (id) => {
    setTasks((prev) =>
      prev.map((item) =>
        item.id === id
          ? { ...item, completed: !item.completed }
          : item
      )
    );
  };

  const completedCount = tasks.filter(
    (item) => item.completed
  ).length;

  const pendingCount = tasks.length - completedCount;

  const clearAll = () => {
    setTasks([]);
  };

  return (
    <div className="dashboard-container">

      <div className="dashboard-box">

        <h1>My Task Dashboard</h1>

        <p className="subtitle">
          Organize your daily activities
        </p>

        <div className="summary">

          <div className="summary-card total">
            <h2>{tasks.length}</h2>
            <p>Total Tasks</p>
          </div>

          <div className="summary-card pending">
            <h2>{pendingCount}</h2>
            <p>Pending</p>
          </div>

          <div className="summary-card completed">
            <h2>{completedCount}</h2>
            <p>Completed</p>
          </div>

        </div>

        <form onSubmit={addTask} className="task-form">

          <input
            type="text"
            placeholder="Enter a new task..."
            value={task}
            onChange={(e) => setTask(e.target.value)}
          />

          <button type="submit">
            + Add Task
          </button>

        </form>

        <div className="task-list">

          <h2>My Tasks</h2>

          {tasks.length === 0 ? (
            <p className="empty">
              No tasks available. Add your first task!
            </p>
          ) : (
            tasks.map((item, index) => (
              <div className="task-card" key={item.id}>

                <div className="task-details">

                  <input
                    type="checkbox"
                    checked={item.completed}
                    onChange={() => toggleTask(item.id)}
                  />

                  <span className={
                    item.completed ? "done" : ""
                  }>
                    {index + 1}. {item.name}
                  </span>

                </div>

                <button
                  className="delete-btn"
                  onClick={() => deleteTask(item.id)}
                  type="button"
                >
                  Delete
                </button>

              </div>
            ))
          )}

        </div>

        {tasks.length > 0 && (
          <button
            className="clear-btn"
            onClick={clearAll}
            type="button"
          >
            Clear All Tasks
          </button>
        )}

      </div>

    </div>
  );
}

export default App;
