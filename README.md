
<!DOCTYPE html>
<html>
<head>
  <title>Minecraft Seat Plan</title>
</head>
<body>

<h1>Minecraft Seat Plan</h1>

<div id="seatPlan"></div>

<script>

const students = [
  {
    name: "Taro",
    seat: 1,
    day: "Saturday",
    time: "10:00",
    frequency: "13"
  },
  {
    name: "Yuki",
    seat: 2,
    day: "Saturday",
    time: "10:00",
    frequency: "24"
  },
  {
    name: "Hana",
    seat: 3,
    day: "Saturday",
    time: "10:00",
    frequency: "every"
  },
  {
    name: "Ken",
    seat: 4,
    day: "Saturday",
    time: "13:00",
    frequency: "13"
  },
  {
    name: "Mika",
    seat: 5,
    day: "Saturday",
    time: "13:00",
    frequency: "24"
  },
  {
    name: "Ren",
    seat: 6,
    day: "Saturday",
    time: "13:00",
    frequency: "every"
  }
];

function createSeatPlan(day, time, week) {

  let result = `<h2>${day} – ${time} – Week ${week}</h2>`;

  for (let student of students) {

    if (
      student.day === day &&
      student.time === time &&
      (
        student.frequency === "every" ||
        student.frequency === week
      )
    ) {

      result += `Seat ${student.seat}: ${student.name}<br>`;

    }
  }

  return result;
}


// Generate seating plans

let output = "";

output += createSeatPlan("Saturday", "10:00", "13");
output += createSeatPlan("Saturday", "10:00", "24");

output += createSeatPlan("Saturday", "13:00", "13");
output += createSeatPlan("Saturday", "13:00", "24");

document.getElementById("seatPlan").innerHTML = output;

</script>

</body>
</html>
