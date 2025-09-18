<script>
    import {onMount, tick} from "svelte";

    const BASE_URL = import.meta.env.VITE_API_URL;

    let leaderboard = [];
    let accessCode = "";
    let studentData = null;
    let highlightId = null;

    const fetchLeaderboard = async () => {
        const res = await fetch(`${BASE_URL}/api/leaderboard/`);
        leaderboard = await res.json();
    }

    const checkStudent = async () => {
        if (!accessCode.trim()) return;

        const res = await fetch(`${BASE_URL}/api/student/${accessCode}/`);
        if (res.ok) {
            studentData = await res.json();

            const index = leaderboard.findIndex(
                (s) => s.access_code === studentData.access_code
            );

            if (index !== -1) {
                highlightId = studentData.access_code;
            } else {
                highlightId = studentData.access_code;
                leaderboard = [...leaderboard, studentData];
            }

            await tick();
            const row = document.getElementById("row-" + studentData.access_code);
            if (row) {
                row.scrollIntoView({behavior: "smooth", block: "center"});
            }
        } else {
            studentData = null;
            alert("Invalid access code!");
        }
    }

    onMount(fetchLeaderboard);
</script>

<div class="container">
    <h1>🏆 Booster 6.0 Leaderboard</h1>

    <div class="input-box">
        <input
                type="text"
                placeholder="Enter Access Code"
                bind:value={accessCode}
                on:keydown={(e) => e.key === 'Enter' && checkStudent()}
        />
        <button on:click={checkStudent}>Check</button>
    </div>

    <div class="card">
        <table>
            <thead>
            <tr>
                <th>Rank</th>
                <th>Name</th>
                <th>Points</th>
            </tr>
            </thead>
            <tbody>
            {#each leaderboard as student}
                <tr id={"row-" + student.access_code} class={student.access_code === highlightId ? "highlight" : student.rank === 1 ? "gold" : student.rank === 2 ? "silver" : student.rank === 3 ? "bronze": ""}>
                    <td>{student.rank}</td>
                    <td>{student.name}</td>
                    <td>{student.points}</td>
                </tr>
            {/each}
            </tbody>
        </table>
    </div>
</div>

<style>
    .container {
        max-width: 800px;
        margin: 40px auto;
        padding: 20px;
        font-family: Arial, sans-serif;
    }

    h1 {
        text-align: center;
        margin-bottom: 20px;
        color: #333;
    }

    .input-box {
        display: flex;
        justify-content: center;
        margin-bottom: 20px;
    }

    .input-box input {
        padding: 10px;
        font-size: 16px;
        border: 2px solid #ccc;
        border-radius: 6px 0 0 6px;
        outline: none;
        width: 250px;
    }

    .input-box button {
        padding: 10px 16px;
        font-size: 16px;
        background: #4caf50;
        color: white;
        border: none;
        border-radius: 0 6px 6px 0;
        cursor: pointer;
        transition: background 0.3s;
    }

    .input-box button:hover {
        background: #45a049;
    }

    .card {
        background: white;
        border-radius: 12px;
        padding: 20px;
        box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }

    table {
        width: 100%;
        border-collapse: collapse;
    }

    th, td {
        text-align: center;
        padding: 12px;
        border-bottom: 1px solid #ddd;
    }

    th {
        background: #f8f8f8;
        color: #555;
    }

    tr:hover {
        background: #f1f1f1;
    }

    tbody tr:nth-child(odd):not(.gold):not(.silver):not(.bronze):not(.highlight) {
        background-color: #fafafa;
    }

    tbody tr:nth-child(even):not(.gold):not(.silver):not(.bronze):not(.highlight) {
        background-color: #ffffff;
    }

    .highlight {
        background: #fff3cd !important;
        font-weight: bold;
    }

    .gold {
        background: #fff9e6;
        color: #d4af37;
        font-weight: bold;
    }

    .silver {
        background: #f5f7fa;
        color: #9e9e9e;
        font-weight: bold;
    }

    .bronze {
        background: #fff3e6;
        color: #cd7f32;
        font-weight: bold;
    }



</style>
