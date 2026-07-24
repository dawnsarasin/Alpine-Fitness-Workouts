import streamlit as st
import datetime
import pandas as pd

# ----------------------------------------------------
# 1. PAGE CONFIGURATION & STATE
# ----------------------------------------------------
st.set_page_config(
   page_title="Alpine Resilience Tracker",
   page_icon="🏔️",
   layout="centered"
)

# Initialize persistent session state for tracking
if 'history' not in st.session_state:
   st.session_state.history = []
if 'streak' not in st.session_state:
   st.session_state.streak = 0

# ----------------------------------------------------
# 2. APP HEADER & THE FINAL 10 COUNTER
# ----------------------------------------------------
st.title("🏔️ Alpine Resilience Tracker")
st.subheader("The Road to 82: The Final 10 Peaks")

# Visual progress bar for remaining peaks
peaks_left = 10
peaks_completed = 82 - peaks_left
progress_percentage = peaks_completed / 82

col1, col2 = st.columns([3, 1])
with col1:
   st.progress(progress_percentage)
with col2:
   st.metric(label="Peaks Left", value=f"{peaks_left} / 82")

# ----------------------------------------------------
# 3. TODAY'S WORKOUT CIRCUIT
# ----------------------------------------------------
st.markdown("---")
st.header("🏃‍♀️ Today's Daily Prep Circuit")
st.caption("Perform this circuit 2-3 times through. Focus on quality and control.")

# Exercise Definitions
exercises = {
   "1. Isometric Calf Holds": {
       "target": "45 seconds per leg",
       "why": "Eliminates deep calf burn/failure when front-pointing for hours on steep snow and ice.",
       "cue": "Stand on step edge, raise heels to 3/4 height, hold perfectly still with a micro-bend in the knee."
   },
   "2. Tibialis Raises": {
       "target": "25 slow repetitions",
       "why": "Acts as a shock absorber during grueling descents, protecting shins and knees.",
       "cue": "Lean back flat against a wall, feet 30cm out. Pull toes as high as possible toward shins."
   },
   "3. Skater Squat to Toe Touch": {
       "target": "10 controlled reps per leg",
       "why": "Simulates stepping over unstable granite blocks on complex ridges where slips are not an option.",
       "cue": "Hinge at hip, hover back knee just above floor, stand up and tap toe with opposite hand."
   },
   "4. Bear Crawl Pull-Throughs": {
       "target": "60 seconds continuous movement",
       "why": "Teaches the core to stabilize a shifting center of gravity while wearing a heavy alpine pack.",
       "cue": "Tabletop position, knees hovering 5cm off floor. Reach across to pull weight to opposite side."
   }
}

# Display Exercises with interactive checkboxes
completed_exercises = 0
for ex_name, details in exercises.items():
   with st.expander(f"{ex_name} — *Target: {details['target']}*", expanded=True):
       st.markdown(f"**Focus:** {details['why']}")
       st.markdown(f"*Form Cue:* {details['cue']}")
       if st.checkbox("Mark as completed", key=f"check_{ex_name}"):
           completed_exercises += 1

# ----------------------------------------------------
# 4. LOGGING & TRACKING INTERFACE
# ----------------------------------------------------
st.markdown("---")
st.header("📝 Log Today's Effort")

with st.form(key="log_form", clear_on_submit=True):
   date_selected = st.date_input("Date", datetime.date.today())
   RPE = st.slider("How fresh did your legs feel? (1 = Exhausted, 10 = Supercharged)", 1, 10, 7)
   notes = st.text_area("Notes (e.g., 'Calves felt tight from yesterday's 12km climb', 'Prepping for Nadelgrat')")

   submit_button = st.form_submit_button(label="Save Daily Entry")

if submit_button:
   # Update local memory
   new_entry = {
       "Date": date_selected.strftime("%Y-%m-%d"),
       "Leg Freshness (1-10)": RPE,
       "Circuit Exercises Done": f"{completed_exercises}/4",
       "Notes": notes if notes else "No notes added."
   }
   st.session_state.history.append(new_entry)
   st.session_state.streak += 1
   st.success("Entry saved successfully! Your readiness data has been updated.")

# ----------------------------------------------------
# 5. VISUALIZING PROGRESSION & CONSISTENCY
# ----------------------------------------------------
if st.session_state.history:
   st.markdown("---")
   st.header("📈 Consistency & Performance Log")

   # Display current consistency streak
   st.metric(label="🔥 Current Daily Streak", value=f"{st.session_state.streak} Days")

   # Convert history into a clean display DataFrame
   df = pd.DataFrame(st.session_state.history)
   st.dataframe(df.set_index("Date"), use_container_width=True)
else:
   st.info("No workouts logged yet. Complete your first circuit above and log your entry to begin tracking your data!")
