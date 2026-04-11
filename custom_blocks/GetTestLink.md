---
name: GetTestLink
---
export const GetTestLink = () => (
  <div style={{ fontFamily: "DM Sans, sans-serif", padding: "0 0 2rem" }}>

        <div className="gtl-wrap">
      <div className="gtl-label">How to get a CJ test link</div>

      <div className="gtl-grid">

        {/* Row 1 */}
        <div className="gtl-step">
          <div className="gtl-num">01</div>
          <div className="gtl-text">Log into<br />CJ Account Manager</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">02</div>
          <div className="gtl-text">Navigate to Tag Testing</div>
          <span className="gtl-breadcrumb">Account › Tag Testing</span>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">03</div>
          <div className="gtl-text">Use existing link<br />or Create Test Link</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">04</div>
          <div className="gtl-text">Name the<br />test link</div>
        </div>

        {/* Row 2 */}
        <div className="gtl-step">
          <div className="gtl-num">05</div>
          <div className="gtl-text">Enter destination URL<br />(must be https://)</div>
        </div>


        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">06</div>
          <div className="gtl-text">Hit<br />Save</div>
        </div>

        <div className="gtl-arrow">→</div>

        <div className="gtl-step">
          <div className="gtl-num">07</div>
          <div className="gtl-text">Click Place Test Order<br />to generate a link</div>
        </div>

        {/* Empty cells to fill row 2 */}
        <div />
        <div />

      </div>

      <div className="gtl-note">
        ↻ Each click on Place Test Order generates a new window with a unique <code>cjevent</code> appended to your URL.
      </div>
    </div>

  </div>
);

<GetTestLink />
