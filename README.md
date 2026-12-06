# MidiCrypt v1.0

**MIDI Watermarking, Channel Scrambling & Copyright Management Utility for Windows**

MidiCrypt is a lightweight, standalone Windows desktop utility that protects Standard MIDI Files (`.mid`, `.midi`) against unauthorized transcription, rearrangement, and editing in Digital Audio Workstations (DAWs) while preserving 100% identical playback in hardware and software MIDI players.

## ✨ Key Features

* **Standalone Portable Executable:** Runs directly via `MidiCrypt.exe` on Windows 10 and Windows 11 with zero installation or external runtime dependencies.
* **Melodic Channel Splitting:** Automatically pairs active melodic channels with free partner channels (skipping GM Drums on Channel 10) and alternates `Note-On` / `Note-Off` pairs while duplicating controller/program events—keeping playback identical while breaking single-track isolation.
* **Probabilistic Track Scattering:** Converts sequences to SMF Format 1 and distributes musical event groups across tracks so individual parts cannot be easily isolated in a DAW.
* **4-Way Redundant Steganographic Watermarking:** Embeds up to 200 characters of owner/copyright attribution across four independent layers (`Meta FF 62`, post-song `CC#49/50`, distributed `CC#39/40`, and post-song `Note-On 0x7D` markers) with automatic tamper detection (`ATTEMPT OF EDITION !`).
* **Independent Copyright Meta (`FF 02`) Editor:** Add, update, or remove standard visible SMF Copyright notices at Tick 0 of Track 0 without scrambling musical tracks or altering existing watermarks.
* **Drag & Drop + Automatic Inspection:** Drop any `.mid` file onto the window to immediately inspect format, PPQN timebase, track count, tick length, existing copyright metadata, and watermark integrity.

## 📥 Installation & Getting Started

1. Download the latest release package containing `MidiCrypt.exe` from the **Releases** page.
2. Place `MidiCrypt.exe` in any folder of your choice (no installation required).
3. Double-click `MidiCrypt.exe` to launch the application.

## 🚀 Usage

1. **Startup Agreement:** Review the startup disclaimer and click **Agree** to open the main workspace.
2. **Load a MIDI File:** Drag and drop a `.mid` file onto the window or click **Browse...**. File metadata and watermark status are analyzed automatically.
3. **Update Copyright Only (Optional):**
   * Enter your copyright notice in **Copyright Meta (Track 0, FF 02 - Independent of Crypt)**.
   * Click **Save Copyright Only** to write `FF 02` metadata without scrambling the tracks.
4. **Scramble & Watermark:**
   * Enter up to 200 characters of ownership text in **Hidden Attributes**.
   * Click **Crypt & Save As...** to generate the scrambled `<filename>_crypted.mid` file.
5. **For more details on how to use the program refer to the included user manual with the download**

## ⚠️ Limitations & Notes

* **Supported Formats:** Standard MIDI Files (SMF Format 0 and Format 1) with PPQN (ticks per quarter note) timing. SMPTE timecode headers are not supported.
* **Single-Pass Encryption:** Already-crypted files cannot be re-encrypted (`File was crypted already`). Always keep your original unencrypted `.mid` project file as a master backup.
* **Minimum Song Length:** The song's tick length must be at least `message_length + 2` to space distributed controller events.

## 👤 Credits & Support

* **Designed & Engineered by:** O. Jagannatha Rao (JagiChan) © 2026
* **Coded using:** Gemini AI (Gemini 3 Pro)
* **Support:** If you find this tool useful, you can support the author at [buymeacoffee.com/jagichan](https://buymeacoffee.com/jagichan).

## 📄 Disclaimer & License

```text
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
