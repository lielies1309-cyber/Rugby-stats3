# Rugby-stats3import React, { useState, useEffect, useMemo } from 'react';
import { initializeApp } from 'firebase/app';
import { 
  getFirestore, 
  collection, 
  doc, 
  setDoc, 
  onSnapshot, 
  addDoc, 
  updateDoc, 
  deleteDoc, 
  query 
} from 'firebase/firestore';
import { 
  getAuth, 
  signInAnonymously, 
  signInWithCustomToken, 
  onAuthStateChanged 
} from 'firebase/auth';
import { 
  Trophy, 
  Plus, 
  History, 
  BarChart2, 
  Home, 
  ChevronLeft, 
  Trash2, 
  Edit3, 
  Save, 
  X, 
  Calendar, 
  MapPin, 
  Users,
  Search,
  UserPlus,
  User
} from 'lucide-react';

// --- Firebase Configuration ---
const firebaseConfig = JSON.parse(__firebase_config);
const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);
const appId = typeof __app_id !== 'undefined' ? __app_id : 'rugby-stats-3';

const TEAMS = {
  POORT: { 
    id: 'poort', 
    name: 'Laerskool Die Poort', 
    color: 'bg-blue-600', 
    text: 'text-blue-600', 
    border: 'border-blue-600',
    hover: 'hover:bg-blue-700'
  },
  MAGALIES: { 
    id: 'magalies', 
    name: 'Laerskool Magalieskruin', 
    color: 'bg-green-600', 
    text: 'text-green-600', 
    border: 'border-green-600',
    hover: 'hover:bg-green-700'
  }
};

export default function App() {
  const [selectedTeam, setSelectedTeam] = useState(null);
  const [user, setUser] = useState(null);
  const [view, setView] = useState('home'); // home, entry, history, stats
  const [matches, setMatches] = useState([]);
  const [searchTerm, setSearchTerm] = useState('');
  const [isEditing, setIsEditing] = useState(null);

  // Auth Initialization
  useEffect(() => {
    const initAuth = async () => {
      if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
        await signInWithCustomToken(auth, __initial_auth_token);
      } else {
        await signInAnonymously(auth);
      }
    };
    initAuth();
    const unsubscribe = onAuthStateChanged(auth, setUser);
    return () => unsubscribe();
  }, []);

  // Sync Matches for Selected Team
  useEffect(() => {
    if (!user || !selectedTeam) return;

    const matchesRef = collection(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`);
    const unsubscribe = onSnapshot(matchesRef, (snapshot) => {
      const matchData = snapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
      matchData.sort((a, b) => new Date(b.date) - new Date(a.date));
      setMatches(matchData);
    }, (error) => {
      console.error("Firestore error:", error);
    });

    return () => unsubscribe();
  }, [user, selectedTeam]);

  // Derived Player Stats Table logic
  const playerStats = useMemo(() => {
    const stats = {};
    matches.forEach(m => {
      if (!m.scorers || !Array.isArray(m.scorers)) return;
      m.scorers.forEach(s => {
        const name = s.name.trim();
        if (!name) return;
        if (!stats[name]) stats[name] = { name, tries: 0, extraPoints: 0, totalPoints: 0, matchesPlayed: 0 };
        stats[name].tries += parseInt(s.tries || 0);
        stats[name].extraPoints += parseInt(s.points || 0); // Conversions/Penalties
        stats[name].totalPoints += (parseInt(s.tries || 0) * 5) + parseInt(s.points || 0);
        stats[name].matchesPlayed += 1;
      });
    });
    return Object.values(stats).sort((a, b) => b.totalPoints - a.totalPoints);
  }, [matches]);

  const handleSaveMatch = async (matchData) => {
    if (!selectedTeam) return;
    const matchesRef = collection(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`);
    
    try {
      if (isEditing) {
        const docRef = doc(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`, isEditing);
        await updateDoc(docRef, matchData);
        setIsEditing(null);
      } else {
        await addDoc(matchesRef, {
          ...matchData,
          createdAt: new Date().toISOString()
        });
      }
      setView('history');
    } catch (e) {
      console.error("Error saving match:", e);
    }
  };

  const handleDeleteMatch = async (id) => {
    if (!confirm('Are you sure you want to delete this match?')) return;
    const docRef = doc(db, 'artifacts', appId, 'public', 'data', `matches_${selectedTeam.id}`, id);
    await deleteDoc(docRef);
  };

  const handleEditMatch = (match) => {
    setIsEditing(match.id);
    setView('entry');
  };

  if (!selectedTeam) {
    return (
      <div className="min-h-screen bg-slate-50 flex flex-col items-center justify-center p-4">
        <div className="max-w-md w-full text-center space-y-8">
          <div className="flex flex-col items-center">
            <div className="bg-white p-4 rounded-full shadow-lg mb-4">
              <Trophy className="w-12 h-12 text-yellow-500" />
            </div>
            <h1 className="text-4xl font-bold text-slate-800 tracking-tight">Rugby Stats3</h1>
            <p className="text-slate-500 mt-2">Kies jou span om te begin</p>
          </div>

          <div className="grid gap-4 w-full">
            <button 
              onClick={() => setSelectedTeam(TEAMS.POORT)}
              className="group bg-white p-6 rounded-2xl shadow-md hover:shadow-xl transition-all border-l-8 border-blue-600 flex items-center justify-between"
            >
              <div className="text-left">
                <h2 className="text-xl font-bold text-blue-600">Laerskool Die Poort</h2>
                <p className="text-slate-400 text-sm">Blou Treine (Divan)</p>
              </div>
              <ChevronLeft className="w-6 h-6 rotate-180 text-blue-600" />
            </button>

            <button 
              onClick={() => setSelectedTeam(TEAMS.MAGALIES)}
              className="group bg-white p-6 rounded-2xl shadow-md hover:shadow-xl transition-all border-l-8 border-green-600 flex items-center justify-between"
            >
              <div className="text-left">
                <h2 className="text-xl font-bold text-green-600">Laerskool Magalieskruin</h2>
                <p className="text-slate-400 text-sm">Groen Masjiene (Liam)</p>
              </div>
              <ChevronLeft className="w-6 h-6 rotate-180 text-green-600" />
            </button>
          </div>
          
          <p className="text-xs text-slate-400 italic">Real-time sync between Kameeldrift and the field</p>
        </div>
      </div>
    );
  }

  return (
    <div className="min-h-screen bg-slate-50 flex flex-col pb-24">
      <header className={`${selectedTeam.color} text-white p-4 shadow-lg sticky top-0 z-10`}>
        <div className="flex items-center justify-between max-w-2xl mx-auto">
          <button onClick={() => setSelectedTeam(null)} className="p-1 hover:bg-white/20 rounded-lg">
            <Home className="w-6 h-6" />
          </button>
          <h1 className="text-lg font-bold truncate">{selectedTeam.name}</h1>
          <div className="w-8"></div>
        </div>
      </header>

      <main className="flex-1 max-w-2xl w-full mx-auto p-4">
        {view === 'entry' && (
          <MatchEntryForm 
            team={selectedTeam} 
            onSave={handleSaveMatch} 
            initialData={isEditing ? matches.find(m => m.id === isEditing) : null}
            onCancel={() => { setView('history'); setIsEditing(null); }}
          />
        )}
        {view === 'history' && (
          <MatchHistory 
            matches={matches} 
            team={selectedTeam} 
            onEdit={handleEditMatch} 
            onDelete={handleDeleteMatch}
            searchTerm={searchTerm}
            setSearchTerm={setSearchTerm}
          />
        )}
        {view === 'stats' && (
          <StatsTable team={selectedTeam} playerStats={playerStats} />
        )}
        {view === 'home' && (
          <Dashboard team={selectedTeam} matches={matches} setView={setView} playerStats={playerStats} />
        )}
      </main>

      <nav className="fixed bottom-0 left-0 right-0 bg-white border-t border-slate-200 px-4 py-3 shadow-2xl z-20">
        <div className="max-w-2xl mx-auto flex justify-around items-center">
          <NavButton active={view === 'home'} onClick={() => setView('home')} icon={<Home />} label="Home" team={selectedTeam} />
          <NavButton active={view === 'history'} onClick={() => setView('history')} icon={<History />} label="Matches" team={selectedTeam} />
          <button 
            onClick={() => setView('entry')}
            className={`-mt-12 w-16 h-16 rounded-full shadow-lg flex items-center justify-center text-white transition-transform active:scale-95 border-4 border-white ${selectedTeam.color}`}
          >
            <Plus className="w-8 h-8" />
          </button>
          <NavButton active={view === 'stats'} onClick={() => setView('stats')} icon={<Trophy />} label="Rankings" team={selectedTeam} />
          <NavButton active={false} onClick={() => setSelectedTeam(null)} icon={<Users />} label="Teams" team={selectedTeam} />
        </div>
      </nav>
    </div>
  );
}

function Dashboard({ team, matches, setView, playerStats }) {
  const lastMatch = matches[0];
  const wins = matches.filter(m => parseInt(m.ourScore) > parseInt(m.opponentScore)).length;
  const topScorer = playerStats[0];

  return (
    <div className="space-y-6">
      <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
        <h2 className="text-xl font-bold text-slate-800 mb-4">Season Overview</h2>
        <div className="grid grid-cols-3 gap-4">
          <div className="text-center">
            <div className={`text-2xl font-black ${team.text}`}>{matches.length}</div>
            <div className="text-[10px] text-slate-500 uppercase font-bold">Played</div>
          </div>
          <div className="text-center">
            <div className="text-2xl font-black text-green-600">{wins}</div>
            <div className="text-[10px] text-slate-500 uppercase font-bold">Wins</div>
          </div>
          <div className="text-center">
            <div className="text-2xl font-black text-slate-400">{matches.length - wins}</div>
            <div className="text-[10px] text-slate-500 uppercase font-bold">Other</div>
          </div>
        </div>
      </div>

      {topScorer && (
        <div className={`bg-gradient-to-r ${team.id === 'poort' ? 'from-blue-600 to-blue-400' : 'from-green-600 to-green-400'} rounded-2xl p-6 text-white shadow-lg`}>
          <div className="flex justify-between items-center">
            <div>
              <p className="text-blue-100 text-xs font-bold uppercase tracking-wider">Top Scorer</p>
              <h3 className="text-2xl font-black">{topScorer.name}</h3>
              <p className="text-sm opacity-90">{topScorer.totalPoints} Points • {topScorer.tries} Tries</p>
            </div>
            <Trophy className="w-12 h-12 opacity-30" />
          </div>
        </div>
      )}

      {lastMatch ? (
        <div className="bg-white rounded-2xl p-6 shadow-sm border border-slate-100">
          <div className="flex justify-between items-center mb-4">
            <h3 className="font-bold text-slate-800">Latest Match</h3>
            <span className="text-[10px] bg-slate-100 text-slate-500 px-3 py-1 rounded-full font-bold">{lastMatch.date}</span>
          </div>
          <div className="flex items-center justify-around py-4">
            <div className="text-center flex-1">
              <div className={`w-14 h-14 ${team.color} rounded-2xl mx-auto flex items-center justify-center text-white font-bold mb-2 shadow-sm`}>
                {team.id === 'poort' ? 'P' : 'M'}
              </div>
              <p className="text-xs font-bold truncate">OURS</p>
            </div>
            <div className="text-4xl font-black text-slate-800 flex gap-2">
              <span>{lastMatch.ourScore}</span>
              <span className="text-slate-300">-</span>
              <span>{lastMatch.opponentScore}</span>
            </div>
            <div className="text-center flex-1">
              <div className="w-14 h-14 bg-slate-100 border border-slate-200 rounded-2xl mx-auto flex items-center justify-center text-slate-400 font-bold mb-2">
                {lastMatch.opponent?.charAt(0) || 'O'}
              </div>
              <p className="text-xs font-bold truncate uppercase">{lastMatch.opponent}</p>
            </div>
          </div>
          <div className="mt-4 pt-4 border-t border-slate-100">
             <div className="flex flex-wrap gap-2">
               {lastMatch.scorers?.map((s, i) => (
                 <span key={i} className="text-[10px] bg-slate-100 px-2 py-1 rounded-md text-slate-600 font-medium">
                   {s.name} ({s.tries}T)
                 </span>
               ))}
             </div>
          </div>
        </div>
      ) : (
        <div className="text-center py-12 bg-white rounded-2xl border-2 border-dashed border-slate-200">
          <p className="text-slate-400">No match records yet.</p>
          <button 
            onClick={() => setView('entry')}
            className={`mt-4 inline-flex items-center gap-2 ${team.color} text-white px-6 py-2 rounded-xl font-bold text-sm shadow-md`}
          >
            <Plus className="w-4 h-4" /> Add Match
          </button>
        </div>
      )}
    </div>
  );
}

function MatchEntryForm({ team, onSave, initialData, onCancel }) {
  const [formData, setFormData] = useState(initialData || {
    opponent: '',
    date: new Date().toISOString().split('T')[0],
    location: '',
    ourScore: 0,
    opponentScore: 0,
    scorers: []
  });

  const [newScorer, setNewScorer] = useState({ name: '', tries: 1, points: 0 });

  const addScorer = () => {
    if (!newScorer.name) return;
    setFormData({
      ...formData,
      scorers: [...formData.scorers, newScorer]
    });
    setNewScorer({ name: '', tries: 1, points: 0 });
  };

  const removeScorer = (index) => {
    const updated = [...formData.scorers];
    updated.splice(index, 1);
    setFormData({...formData, scorers: updated});
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    onSave(formData);
  };

  return (
    <div className="space-y-4 pb-12">
      <form onSubmit={handleSubmit} className="bg-white rounded-2xl p-6 shadow-xl space-y-6 border border-slate-100">
        <div className="flex justify-between items-center">
          <h2 className="text-2xl font-black text-slate-800">{initialData ? 'Update Match' : 'New Match Result'}</h2>
          <button type="button" onClick={onCancel} className="bg-slate-100 p-2 rounded-full text-slate-500">
            <X className="w-5 h-5" />
          </button>
        </div>

        <div className="space-y-4">
          <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
            <div>
              <label className="block text-xs font-black text-slate-500 uppercase mb-1">Opponent</label>
              <input required className="w-full p-3 bg-slate-50 rounded-xl border-none focus:ring-2 focus:ring-blue-500 outline-none font-semibold" placeholder="Opponent Name" value={formData.opponent} onChange={e => setFormData({...formData, opponent: e.target.value})} />
            </div>
            <div>
              <label className="block text-xs font-black text-slate-500 uppercase mb-1">Match Date</label>
              <input required type="date" className="w-full p-3 bg-slate-50 rounded-xl border-none outline-none font-semibold" value={formData.date} onChange={e => setFormData({...formData, date: e.target.value})} />
            </div>
          </div>

          <div className="bg-slate-50 p-4 rounded-2xl flex items-center justify-between gap-4">
            <div className="flex-1 text-center">
              <label className="block text-[10px] font-black text-slate-400 uppercase mb-1">Our Score</label>
              <input type="number" className="w-full text-center text-3xl font-black bg-transparent outline-none text-slate-800" value={formData.ourScore} onChange={e => setFormData({...formData, ourScore: e.target.value})} />
            </div>
            <div className="text-2xl font-black text-slate-200 mt-4">-</div>
            <div className="flex-1 text-center">
              <label className="block text-[10px] font-black text-slate-400 uppercase mb-1">Opponent Score</label>
              <input type="number" className="w-full text-center text-3xl font-black bg-transparent outline-none text-slate-800" value={formData.opponentScore} onChange={e => setFormData({...formData, opponentScore: e.target.value})} />
            </div>
          </div>

          <div>
            <label className="block text-xs font-black text-slate-500 uppercase mb-2">Location</label>
            <input className="w-full p-3 bg-slate-50 rounded-xl border-none outline-none font-semibold" placeholder="e.g. Home, Away, School Name" value={formData.location} onChange={e => setFormData({...formData, location: e.target.value})} />
          </div>

          <div className="pt-4 border-t border-slate-100">
            <h3 className="text-sm font-black text-slate-800 uppercase mb-4 flex items-center gap-2">
              <User className="w-4 h-4" /> Match Scorers
            </h3>
            
            <div className="space-y-3 mb-4">
              {formData.scorers.map((s, idx) => (
                <div key={idx} className="flex items-center justify-between bg-white border border-slate-100 p-3 rounded-xl shadow-sm">
                  <div>
                    <span className="font-bold text-slate-800">{s.name}</span>
                    <p className="text-[10px] text-slate-400 font-bold uppercase">{s.tries} Tries • {s.points} Extra Points</p>
                  </div>
                  <button type="button" onClick={() => removeScorer(idx)} className="text-red-400 p-1">
                    <Trash2 className="w-4 h-4" />
                  </button>
                </div>
              ))}
            </div>

            <div className="bg-slate-50 p-3 rounded-2xl flex gap-2 items-end">
              <div className="flex-[2]">
                <label className="block text-[9px] font-black text-slate-400 uppercase mb-1 pl-1">Name</label>
                <input className="w-full p-2 bg-white rounded-lg border-none text-sm font-bold" placeholder="Player Name" value={newScorer.name} onChange={e => setNewScorer({...newScorer, name: e.target.value})} />
              </div>
              <div className="flex-1">
                <label className="block text-[9px] font-black text-slate-400 uppercase mb-1 text-center">Tries</label>
                <input type="number" className="w-full p-2 bg-white rounded-lg border-none text-sm text-center font-bold" value={newScorer.tries} onChange={e => setNewScorer({...newScorer, tries: e.target.value})} />
              </div>
              <div className="flex-1">
                <label className="block text-[9px] font-black text-slate-400 uppercase mb-1 text-center">Other Pts</label>
                <input type="number" className="w-full p-2 bg-white rounded-lg border-none text-sm text-center font-bold" value={newScorer.points} onChange={e => setNewScorer({...newScorer, points: e.target.value})} />
              </div>
              <button type="button" onClick={addScorer} className={`${team.color} text-white p-2.5 rounded-lg shadow-md`}>
                <UserPlus className="w-5 h-5" />
              </button>
            </div>
          </div>
        </div>

        <button type="submit" className={`w-full py-4 rounded-2xl text-white font-black text-lg shadow-xl transition-all active:scale-95 ${team.color}`}>
          {initialData ? 'UPDATE RECORD' : 'SAVE MATCH RECORD'}
        </button>
      </form>
    </div>
  );
}

function MatchHistory({ matches, team, onEdit, onDelete, searchTerm, setSearchTerm }) {
  const filteredMatches = matches.filter(m => 
    m.opponent.toLowerCase().includes(searchTerm.toLowerCase()) || 
    m.location.toLowerCase().includes(searchTerm.toLowerCase())
  );

  return (
    <div className="space-y-4">
      <div className="relative">
        <Search className="absolute left-4 top-1/2 -translate-y-1/2 text-slate-400 w-5 h-5" />
        <input 
          className="w-full pl-12 pr-4 py-4 rounded-2xl bg-white border border-slate-100 shadow-sm outline-none focus:ring-2 focus:ring-blue-500 font-medium"
          placeholder="Search matches..."
          value={searchTerm}
          onChange={e => setSearchTerm(e.target.value)}
        />
      </div>

      <div className="space-y-4 pb-20">
        {filteredMatches.map(match => {
          const isWin = parseInt(match.ourScore) > parseInt(match.opponentScore);
          return (
            <div key={match.id} className="bg-white rounded-2xl p-5 shadow-sm border border-slate-100 relative overflow-hidden">
              <div className={`absolute left-0 top-0 bottom-0 w-2 ${isWin ? 'bg-green-500' : 'bg-red-400'}`}></div>
              <div className="flex justify-between items-start">
                <div>
                  <h3 className="text-xl font-black text-slate-800">vs {match.opponent}</h3>
                  <div className="flex items-center gap-3 mt-1 text-slate-400 font-bold text-[10px] uppercase">
                    <span className="flex items-center"><Calendar className="w-3 h-3 mr-1" /> {match.date}</span>
                    <span className="flex items-center"><MapPin className="w-3 h-3 mr-1" /> {match.location}</span>
                  </div>
                </div>
                <div className="text-right">
                  <div className="text-2xl font-black text-slate-800">{match.ourScore} - {match.opponentScore}</div>
                  <div className={`text-[10px] font-black uppercase ${isWin ? 'text-green-600' : 'text-slate-400'}`}>{isWin ? 'Win' : 'Loss/Draw'}</div>
                </div>
              </div>
              
              {match.scorers?.length > 0 && (
                <div className="mt-4 flex flex-wrap gap-2">
                  {match.scorers.map((s, idx) => (
                    <span key={idx} className="bg-slate-50 px-2 py-1 rounded text-[10px] font-bold text-slate-600 border border-slate-100">
                      {s.name} ({s.tries}T {s.points > 0 ? `+${s.points}P` : ''})
                    </span>
                  ))}
                </div>
              )}

              <div className="flex justify-end gap-3 mt-4 pt-4 border-t border-slate-50">
                <button onClick={() => onEdit(match)} className="flex items-center gap-1 text-xs font-bold text-slate-400 hover:text-blue-600">
                  <Edit3 className="w-4 h-4" /> EDIT
                </button>
                <button onClick={() => onDelete(match.id)} className="flex items-center gap-1 text-xs font-bold text-slate-400 hover:text-red-500">
                  <Trash2 className="w-4 h-4" /> DELETE
                </button>
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

function StatsTable({ team, playerStats }) {
  return (
    <div className="space-y-4">
      <div className="bg-white rounded-3xl shadow-xl border border-slate-100 overflow-hidden">
        <div className={`${team.color} p-6 text-white text-center`}>
          <p className="text-xs font-black uppercase tracking-widest opacity-80 mb-1">Season Rankings</p>
          <h2 className="text-3xl font-black tracking-tight">PLAYER LEADERBOARD</h2>
        </div>
        
        <div className="overflow-x-auto">
          <table className="w-full">
            <thead>
              <tr className="bg-slate-50 text-left">
                <th className="px-6 py-4 text-[10px] font-black text-slate-400 uppercase tracking-widest">Player</th>
                <th className="px-4 py-4 text-[10px] font-black text-slate-400 uppercase text-center tracking-widest">GP</th>
                <th className="px-4 py-4 text-[10px] font-black text-slate-400 uppercase text-center tracking-widest">Tries</th>
                <th className="px-6 py-4 text-[10px] font-black text-slate-400 uppercase text-center tracking-widest">Total Pts</th>
              </tr>
            </thead>
            <tbody className="divide-y divide-slate-50">
              {playerStats.length > 0 ? (
                playerStats.map((player, idx) => (
                  <tr key={player.name} className="hover:bg-slate-50/50 transition-colors">
                    <td className="px-6 py-5">
                      <div className="flex items-center gap-3">
                        <span className={`w-6 h-6 rounded-full flex items-center justify-center text-[10px] font-black ${idx === 0 ? 'bg-yellow-100 text-yellow-700' : idx === 1 ? 'bg-slate-200 text-slate-600' : 'bg-slate-100 text-slate-400'}`}>
                          {idx + 1}
                        </span>
                        <span className="font-black text-slate-800 text-sm">{player.name}</span>
                      </div>
                    </td>
                    <td className="px-4 py-5 text-center font-bold text-slate-400 text-xs">{player.matchesPlayed}</td>
                    <td className="px-4 py-5 text-center font-bold text-slate-800 text-sm">{player.tries}</td>
                    <td className="px-6 py-5 text-center">
                      <span className={`px-4 py-1.5 rounded-full text-xs font-black text-white shadow-sm ${team.color}`}>
                        {player.totalPoints}
                      </span>
                    </td>
                  </tr>
                ))
              ) : (
                <tr>
                  <td colSpan="4" className="px-6 py-20 text-center">
                    <div className="flex flex-col items-center text-slate-300">
                      <Users className="w-12 h-12 mb-2" />
                      <p className="font-bold">No player stats recorded yet.</p>
                    </div>
                  </td>
                </tr>
              )}
            </tbody>
          </table>
        </div>
      </div>
      
      <div className="bg-blue-50 p-4 rounded-2xl border border-blue-100">
        <p className="text-[10px] text-blue-800 font-bold uppercase mb-1 flex items-center gap-1">
           Scoring Rule
        </p>
        <p className="text-xs text-blue-700 leading-relaxed">
          Tries are worth 5 points. "Other Points" (Conversions/Penalties) are added manually. Total = (Tries x 5) + Other.
        </p>
      </div>
    </div>
  );
}

function NavButton({ active, onClick, icon, label, team }) {
  return (
    <button 
      onClick={onClick}
      className={`flex flex-col items-center gap-1 transition-all ${active ? team.text : 'text-slate-400'}`}
    >
      <div className={`${active ? 'scale-110 -translate-y-1' : ''} transition-all duration-300`}>
        {React.cloneElement(icon, { size: 22, strokeWidth: active ? 3 : 2 })}
      </div>
      <span className="text-[9px] font-black uppercase tracking-widest">{label}</span>
    </button>
  );
}
