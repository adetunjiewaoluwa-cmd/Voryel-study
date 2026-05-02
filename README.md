// @ts-nocheck
import { useEffect, useState } from "react"; import { createClient } from "@supabase/supabase-js";

// ============================== // IMPORTANT CONTENT POLICY // ============================== // Voryel Study does NOT store leaked/copyrighted exam questions. // Only uses: // - Tutor-created questions // - User-generated questions // - Original practice questions // - Public educational content // ==============================

// ============================== // SUPABASE SETUP // ============================== const supabaseUrl = "YOUR_SUPABASE_URL"; const supabaseAnonKey = "YOUR_SUPABASE_ANON_KEY"; const supabase = createClient(supabaseUrl, supabaseAnonKey);

// ============================== // MAIN APP // ============================== export default function App() { const [user, setUser] = useState(null); const [questions, setQuestions] = useState([]); const [current, setCurrent] = useState(0); const [score, setScore] = useState(0); const [isAdmin, setIsAdmin] = useState(false);

// ADMIN EMAIL (temporary simple role system) const ADMIN_EMAIL = "admin@voryel.com";

// ============================== // AUTH // ============================== useEffect(() => { supabase.auth.getUser().then(({ data }) => { const u = data?.user || null; setUser(u);

if (u?.email === ADMIN_EMAIL) { setIsAdmin(true); } }); const { data: listener } = supabase.auth.onAuthStateChange((_, session) => { const u = session?.user || null; setUser(u); if (u?.email === ADMIN_EMAIL) { setIsAdmin(true); } }); return () => listener?.subscription?.unsubscribe(); 

}, []);

// ============================== // FETCH QUESTIONS // ============================== useEffect(() => { async function fetchQuestions() { const { data } = await supabase.from("questions").select("*"); setQuestions(data || []); } fetchQuestions(); }, []);

// ============================== // LOGIN // ============================== const login = async () => { const email = prompt("Email"); const password = prompt("Password");

await supabase.auth.signInWithPassword({ email, password }); 

};

// ============================== // ANSWER QUIZ // ============================== const answer = (opt) => { const q = questions[current]; if (!q) return;

if (opt === q.answer) setScore(score + 1); setCurrent(current + 1); 

};

// ============================== // ADD QUESTION (ADMIN ONLY) // ============================== const addQuestion = async () => { const question = prompt("Question?"); const options = prompt("Options (comma separated)").split(","); const answer = prompt("Correct answer"); const subject = prompt("Subject"); const level = prompt("Level (WAEC/JAMB/UNI)");

await supabase.from("questions").insert([ { question, options, answer, subject, level } ]); alert("Question added!"); 

};

// ============================== // UI // ============================== return ( 

{/* HEADER */} <header className="flex justify-between items-center bg-white p-4 rounded-xl shadow"> <h1 className="text-xl font-bold text-blue-600">Voryel Study</h1> <div className="flex gap-2"> <button onClick={login} className="bg-blue-600 text-white px-3 py-2 rounded"> {user ? "Logged In" : "Login"} </button> {isAdmin && ( <button onClick={addQuestion} className="bg-green-600 text-white px-3 py-2 rounded"> Add Question </button> )} </div> </header> {/* HERO */} <section className="text-center mt-6"> <h2 className="text-2xl font-bold"> Study Smarter. Pass WAEC, JAMB & University Exams </h2> </section> {/* QUIZ */} <section className="mt-6 bg-white p-4 rounded-xl shadow"> <h3 className="font-bold">Quiz Section</h3> {questions.length === 0 ? ( <p>Loading...</p> ) : current >= questions.length ? ( <div> <h2 className="font-bold text-xl">Done!</h2> <p>Score: {score}/{questions.length}</p> </div> ) : ( <div> <p className="font-semibold mt-2"> {questions[current].question} </p> <div className="mt-3 grid gap-2"> {questions[current].options.map((o, i) => ( <button key={i} onClick={() => answer(o)} className="bg-blue-100 p-2 rounded" > {o} </button> ))} </div> </div> )} </section> {/* PREMIUM */} <section className="mt-6 bg-white p-4 rounded-xl shadow"> <h3 className="font-bold">Premium Plan</h3> <p>Unlimited access + AI help</p> <h2 className="text-xl font-bold">₦1,000 / month</h2> </section> </div> 

); }

# Voryel-study.
